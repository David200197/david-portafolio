---
title: 'From Node.js to Go in two weeks: porting a critical process and no longer waiting for the database'
createAt: '2026-12-29'
updateAt: '2026-12-29'
author: 'David Alfonso Pereira'
authorPhoto: '/david-portafolio/profile.webp'
authorPhotoAlt: 'David Alfonso'
tags:
  [
    'go',
    'nodejs',
    'btas',
    'migration',
    'performance',
    'mongodb',
    'testing',
    'observability',
    'ai',
  ]
description: 'How we used BTAS to port the most critical write process of a real-time system to Go, why we then built an in-memory persistor, and why none of it would have been possible without context: tests, metrics and code.'
image: '/david-portafolio/blogs/node_to_go_persistor.webp'
---

# From Node.js to Go in two weeks: porting a critical process and no longer waiting for the database

<img src="/david-portafolio/blogs/node_to_go_persistor.webp" alt="From Node.js to Go with an in-memory persistor" class="img-blog" />

A few months ago I wrote about [BTAS](/david-portafolio/en/blogs/btas), a methodology for migrating code between languages while preserving its behavior. I explained it through María and her payment gateway, a made-up case.

This article is about a real one. In two weeks we ported the most critical process of a real-time system from Node.js to Go, and then changed the way it saves its data. They were two different solutions to two different problems, and the second problem only became obvious once the first solution was up and running.

---

## The process that can't be late

The system receives continuous updates from several external sources. Each update is a batch: tens or hundreds of records, each with its own nested items. For every batch, the write process has to:

1. Read the current state of those records from the database.
2. Merge it with what just arrived, following quite a few rules.
3. Save the result.
4. Notify whoever is watching over WebSocket.

In a system like this, correct data that arrives late looks a lot like incorrect data.

The process ran on Node.js with NestJS and MongoDB, and it worked well. The trouble started as we added more sources.

---

## First problem: a single thread

Node.js is excellent when the work is mostly waiting: a query, an HTTP request, a file. But merging, comparing and converting thousands of objects is CPU work, and **a Node process runs your JavaScript on a single thread**.

If ten batches arrive at once, all ten share that thread and all of them take longer. Giving the container more cores doesn't help, because the process doesn't use them.

The usual way out is to run more instances, and that's what we were doing. It works, but it forces you to multiply containers based on the number of sources, when what should matter is the CPU you actually use.

### Why Go and not Rust?

The title of my BTAS article says "Deploy in Rust", so it's a fair question. We compared both and chose Go for practical reasons:

- **The work is mixed.** There is a lot of CPU work, but also a lot of waiting on the network and the database. That narrows Rust's advantage.
- **It uses every core in a single process**, with goroutines and no ceremony.
- **Dynamic data is more comfortable** to handle than in Rust.
- **The learning curve from TypeScript is much gentler**, and someone has to maintain that code.

BTAS doesn't depend on the target. What matters is preserving the behavior, and you pick the language to fit the problem.

---

## The port: BTAS outside the lab

This is the rule we set at the start of the plan:

> If the migration's tests are the same as the original ones and both pass, the migration was a success.

To make that verifiable, we extracted the specification from the system that already worked, in three ways.

### 1. Scenarios that know nothing about languages

Each scenario is a JSON file with the initial state, the incoming message and everything that must happen afterwards:

```json
{
  "id": "SCN-042",
  "given": { "database": { "items": [{ "_id": "a1", "price": "10.00" }] } },
  "when": { "message": { "id": "a1", "price": "12.50" } },
  "then": {
    "database": { "items": [{ "_id": "a1", "price": "12.50" }] },
    "websocket": [{ "id": "a1", "price": "12.50" }]
  }
}
```

Node and Go ran **the same files**. Only the program running them changed. We ended up with 109 scenarios like this one.

### 2. Recorded answers from the original code

For pure functions we did something more direct: run the real Node function with many inputs, save every result, and require Go to return exactly the same thing. That added up to more than 6,000 cases.

This is where we found the details nobody remembers when they say "it's just a translation":

- JavaScript and Go don't lowercase certain characters the same way.
- `new Date()` accepts formats that Go rejects.
- `undefined` and `null` are different things, and sometimes that difference reaches the database.
- Integers and decimals are stored as different types in MongoDB.
- The ORM was doing invisible work: default values, automatic dates, discarded fields.

Each of those is a bug that would have shown up in production weeks later.

### 3. The end-to-end tests we already had

We also ported the end-to-end suite, with around 880 cases running against a real database.

### What about the original's bugs?

We found some odd behavior in the Node code. It's tempting to fix it along the way, but our rule was to **replicate it, mark it in the code and write it down**, then decide later.

If you fix things while you migrate and something comes out different, you can no longer tell whether it's an improvement or a porting mistake.

### What didn't go perfectly

In the BTAS article I argued that the target code should be idiomatic, not "JavaScript in disguise". Well, our first Go version looked far too much like JavaScript: data moved around as dynamic objects instead of structs. It was the fastest way to get the tests passing, and Go paid for it in memory and garbage collection.

The difference is that, with the tests green, we could fix it without fear. A CPU and memory profile showed us where the time was going, and with a few optimizations the processing time for a large batch dropped from about 402 ms to 270 ms, with half the memory allocated.

**First correct, then fast.** That order only works if you have a way to check that it's still correct.

### What we gained from the port

- **Real parallelism.** A single process spreads batches across every core, and a heavy batch no longer holds up the rest.
- **Guaranteed order.** Batches from the same channel are processed in the order they arrive, and those from different channels run in parallel.
- **Controlled pressure.** When there is too much work, the internal queue has a limit. Before, everything piled up on the same thread.

---

## Second problem: Go waits too

With the process running in Go, the metrics showed that some batches were still arriving late. This was the breakdown of a representative one:

| Stage                | Share of total time |
| -------------------- | ------------------- |
| Waiting in the queue | ~88%                |
| Being processed      | ~12%                |

And within that 12%, **83% went into reading and writing the records in the database**.

The chain of causes was clear. Since the batches of a channel run in order, each one waits for the previous one. If processing a batch takes slightly longer than the interval between batches, the queue grows without end. And the batch was slow because it didn't finish until the database confirmed the write.

Go solved the CPU problem, but **no language makes the database answer sooner**. The design had to change.

---

## The persistor: respond now, save right after

The idea fits in one sentence: the batch works on an in-memory copy, and a separate process, the **persistor**, takes the changes to the database.

```text
BEFORE
batch ─► read DB ─► compute ─► write DB ─► notify ─► next batch

NOW
batch ─► memory ─► compute ─► memory ─► notify ─► next batch
                                │
                                └─► persistor ─► DB (only what changed)
```

Think of a restaurant. Before, the waiter took the order, walked to the storeroom, updated the inventory and only then served the next table. Now they write it in their notepad and keep serving, while someone else steadily copies the notes into the inventory.

Simplified, the persistor's loop looks like this:

```go
func (p *Persistor) Run(ctx context.Context) {
	for ctx.Err() == nil {
		changed := p.store.TakeChanged()
		if len(changed) == 0 {
			p.sleep(ctx, idlePause)
			continue
		}

		// Only the fields that differ from the last saved version.
		diffs := diff(changed)

		if err := p.db.Write(ctx, diffs); err != nil {
			// Nothing is lost: the entries stay pending for the next round.
			p.store.MarkPending(changed)
			p.sleep(ctx, errorPause)
			continue
		}
		p.store.MarkSaved(changed)
	}
}
```

The hard part isn't the loop, but the decisions around it.

**It writes differences, not whole documents.** Other processes modify the same records: scheduled jobs, the admin panel. If the persistor saved the full document, it would wipe out those changes. Because it writes only the fields it modified, they can coexist.

**It detects collisions.** Before writing, it checks whether anyone else touched the record. If so, it doesn't overwrite the other change: depending on the case, it either rereads the data and applies its own changes on top, or drops the record from memory so the next batch reads it fresh.

**Memory doesn't grow forever.** A record comes in with its first update and leaves after a minute without receiving any.

**If the database fails, the batch doesn't.** The changes stay pending and are retried.

### The results

Measured with our benchmark, with the records already in memory:

| Batch                  | Before | With persistor |
| ---------------------- | ------ | -------------- |
| 50 records × 5 items   | 44 ms  | **18 ms**      |
| 200 records × 10 items | 267 ms | **168 ms**     |

The database also receives fewer queries and fewer writes, because whatever didn't change is left alone.

### What it costs

None of this is free, and it's worth saying so:

- **The database finds out a little later**, usually between tens and hundreds of milliseconds. Anyone reading it in that window sees the previous state.
- **A restart loses whatever wasn't saved yet.** We accept that because the sources send information again. If your source sends each change only once, think very carefully about it.
- **Only one replica per partition.** Two processes holding different copies of the same record would be a problem.
- **More CPU overall.** In the worst case we measured between 14% and 43% more. The work didn't disappear, it moved out of the path that was in a hurry.
- **The first batch for a record that isn't in memory is slower** than before.

If you're moving money from one account to another, don't use this pattern. If you process a constant stream where the latest value is the one that counts, it may be a very good fit.

---

## Why not do both at once?

In the BTAS article I wrote that the methodology doesn't apply when you want to change the architecture fundamentally. The persistor is exactly that kind of change, which is why these were two separate steps:

1. **Port:** the language changes and the behavior stays identical.
2. **Persistor:** the design changes, with the language already stable.

The interesting part is that the tests from the first step became the safety net for the second. Of the 109 scenarios, only 5 changed, and that was due to a deliberate, documented decision: a record with no changes no longer updates its modification date. We also retired the tests that required the batch to fail along with the database, because that was precisely what we wanted to stop doing.

Then we ran the same scenarios in two ways: with empty memory and with the records already loaded. The expectations were the same in both cases.

The tests you write for a migration don't get thrown away at the end. They become the specification of the new system.

---

## What made it possible: context

We did this work with AI, and a year ago I wrote that [everything in AI works with context](/david-portafolio/en/blogs/about_context_in_ia). Back then I was talking about attaching files and making use of the reports your tools generate. The idea here is the same, just on a different scale.

"Port this service to Go" would have produced code that compiles and fails on a hundred details. What made the difference was what the AI had in front of it:

| Context                     | What it answered                                            |
| --------------------------- | ----------------------------------------------------------- |
| **The original code**       | What the system really does, not what its comments say      |
| **The tests**               | What counts as correct, and when the work is done           |
| **The database schemas**    | Types, default values and invisible rules                   |
| **The Grafana metrics**     | Where the problem really is                                 |
| **Profiles and benchmarks** | Whether a change improved something or only seemed to       |
| **Written decisions**       | Why something is the way it is, so nobody has to reargue it |

### Metrics are context too

In that article I described how a Lighthouse report turned generic advice into specific recommendations. The Grafana metrics did the same thing here.

The process writes one line of JSON per batch with the duration of each phase, and we built the dashboards from that. "It's slow" is no use to anyone, whether a person or an AI. But "88% of the time is queueing, and 83% of the rest is the database" practically hands you the solution. **The persistor came from reading those metrics.**

There's another example I like even more. The process kept running out of memory every so often, and the obvious suspect was the persistor, because it keeps things in memory. We added memory metrics and followed the trail somewhere else: a merge rule that concatenated lists instead of replacing them. Every batch added a full copy, and some documents had grown to tens of thousands of repeated elements.

With that lead we fixed the cause. And when we replayed real workloads, we saw how much the dynamic objects inherited from the port still weighed, so we moved the bulkiest data to shared structs. On that workload, CPU per batch dropped from 6.7 to 1.5 seconds, and live memory from 1.3 GB to 0.34 GB.

Without metrics, we would have blamed the persistor.

---

## What I take away

1. **Measure before choosing the solution.** We had a CPU problem and a waiting problem. Changing languages only fixed the first.
2. **Port first, redesign later.** If you do both at once, you won't know which one broke what.
3. **Tests are the specification.** They helped us port, optimize and change the architecture.
4. **Replicate the bugs and write them down.** Fixing them is a separate task.
5. **Write down what you lose.** A solution with no costs is a solution you haven't understood yet.
6. **Invest in context.** Tests, metrics and written decisions help your team today, and the AI you work with tomorrow.

BTAS provided the method and context provided the information. AI sped up the work, but what allowed us to trust the result was there before we wrote the first line of Go: a well-tested, well-measured system.

If you're thinking about migrating something critical, don't start by choosing the language. Start by asking yourself: **how would I know that the new system does the same as the old one?** Once you can answer that, everything else gets much easier.
