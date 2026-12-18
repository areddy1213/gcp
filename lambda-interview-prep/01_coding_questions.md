# 01: Coding Questions (Lambda, Inc.)

Legend: ✅ reported by a candidate · ⚠️ editorial/practice prompt from a prep site, **not** confirmed as a Lambda question · 🔍 my own model answer or inference.

**Summary of the public data.** Only **three coding prompts** are candidate-reported for Lambda. Only one has a known problem statement, the KV store on a block device. Reports agree that the coding rounds are **practical** (test suites, OOP, low-level design), **not LeetCode puzzles**. Section C collects the practice prompts that prep sites attach to Lambda, kept apart because nobody reported being asked them.

| # | Question | Status | Role / level | Year | Sources (frequency) |
|---|---|---|---|---|---|
| C1 | Persistent KV store on a fixed-size block device | ✅ | SWE, tech phone screen | 2026 | 1Point3Acres, PracHub, TechPrep (3 platforms, likely 2–3 candidates) |
| C2 | OOP / low-level-design problem in Python or Go | ✅ (prompt not disclosed) | SWE backend; Senior SWE | 2025, 2026 | Glassdoor, Blind (2) |
| C3 | Fit and optimize a model on COCO in 2 hours | ✅ | ML Engineer Intern | 2022 | Glassdoor (1), echoed in PracHub DS guide |
| P1–P6 | Rate limiter, interval sweep, keyset pagination, idempotent create, SQL fan-out, billing reconciliation | ⚠️ | "SWE" (PracHub practice) | 2026 | PracHub guide only |

---

## C1. Persistent key-value store on a fixed-size block device ✅

| Field | Value |
|---|---|
| Round | Technical phone screen (60–75 min per TechPrep) |
| Role | Software Engineer (full-time; 1Point3Acres tag "Master") |
| Reported | Oct 2026 (1Point3Acres 1194921 and PracHub, dated Oct 25 2026). TechPrep's write-up is undated. |
| Environment | Existing **multi-file** storage/backend module and a **pre-written unit test suite**. "Passing all test cases" is required. **No AI tools.** Screen share. |
| Language | Not stated for this round. Python or Go is reported elsewhere at Lambda. |
| Difficulty | PracHub: medium (the hub card once showed hard) |
| Sources | [1Point3Acres 1194921](https://www.1point3acres.com/interview/thread/1194921) · [PracHub](https://prachub.com/interview-questions/implement-a-persistent-key-value-store-on-top-of-a-fixed-size-block-device) · [TechPrep phone-screen page](https://www.techprep.app/companies/lambda-labs/rounds/technical-phone-screen) ("Block-Backed Key-Value Store") |

### Problem statement (from public sources)
> Implement a persistent key-value store on top of a block device that can only read and write
> **whole fixed-size blocks**.

PracHub's overview says the problem tests:
1. On-device **layout design**
2. **Values that span several blocks**
3. **Free-space reuse**
4. **Rebuilding state on reopen** (persistence across restarts)
5. **Crash-safe overwrites**

The exact API and test cases are behind a login or paywall on every platform. The interface below is my **illustrative guess**, not the real one.

```python
# 🔍 Illustrative only. The real harness will differ.
class BlockDevice:
    block_size: int            # e.g., 512 or 4096 bytes
    num_blocks: int
    def read_block(self, idx: int) -> bytes: ...
    def write_block(self, idx: int, data: bytes) -> None: ...   # len(data) == block_size

class KVStore:
    def __init__(self, dev: BlockDevice): ...   # open: format if blank, else recover state
    def put(self, key: bytes, value: bytes) -> None: ...
    def get(self, key: bytes) -> bytes | None: ...
    def delete(self, key: bytes) -> None: ...
```

### Clarifying questions to ask (🔍)
- Block size, device size, and maximum key and value sizes. Can a key exceed one block?
- Is a `write_block` atomic, or can it tear? What exactly does a "crash" mean in the tests? Usually it means a dropped device handle followed by a reopen, sometimes with a simulated partial write.
- Is there a `flush`/`sync` call, or is every `write_block` durable?
- Is concurrency in scope (single-threaded or thread-safe)?
- What happens on ENOSPC? An existing value must never be corrupted by a failed `put`.

### Recommended design for a 60-minute round (🔍): log-structured with copy-on-write

**On-device layout**
```
Block 0        : superblock {magic, version, block_size, format_id}
Blocks 1..N-1  : record extents
Record header  : {magic, seq:u64, flags(PUT|TOMBSTONE), key_len, val_len, n_blocks, crc32}
                 followed by key bytes, then value bytes, spanning n_blocks contiguous blocks
                 (or a linked chain: each block stores next_block)
```

**In-memory state, rebuilt on open**
- `index: dict[key] -> (start_block, n_blocks, seq)`
- `free: bitmap[num_blocks]` (or a sorted free-extent list)
- `next_seq: int`

**Operations**
- `put(k, v)`
  1. `n = ceil((HDR + len(k) + len(v)) / B)`. Allocate `n` free blocks **before** touching the old record. If that fails, raise and leave the old value intact.
  2. Write the payload blocks, then the header with a CRC over header + payload. If blocks can tear, write the header block **last** so it acts as the commit point.
  3. Update the index, then free the old extent in the in-memory bitmap only. Old blocks are never overwritten before the new record is durable.
- `get(k)`: look up the index, read `n` blocks, verify the CRC, slice out the value.
- `delete(k)`: write a one-block **tombstone** record with a higher seq, remove the key from the index, free the old extent.
- **Open / recover**: scan every block. Any block that parses as a header with a valid CRC is a record. Keep the **highest seq per key**. A tombstone wins over older PUTs. Every block not covered by a live record is free. Set `next_seq = max_seq + 1`.

**Why this is crash-safe:** live data is never overwritten in place. A crash mid-`put` leaves either the old record (new one incomplete, CRC fails) or the new record (higher seq). Both are consistent states.

**Subtle points interviewers probe (🔍)**
- **Tombstone lifetime.** Don't reclaim a tombstone's block while an older valid PUT for that key could still exist on the device, or the deleted key comes back after recovery. Simplest rule: keep tombstones until a compaction pass rewrites the live set. Alternative: drop a tombstone once the older record's blocks have been overwritten.
- **Freeing old extents and reusing them.** This is safe because recovery picks the highest seq. A partially overwritten old record fails its CRC and is ignored.
- **Recovery cost.** A full scan is O(device). Improvement: periodically checkpoint the index into reserved blocks, and keep two superblock slots (A/B) that each record `{checkpoint_ptr, seq, crc}`. On open, take the newer valid slot, then replay only records written after the checkpoint. This is shadow paging.
- **Fragmentation.** Contiguous extents need first-fit or best-fit over the bitmap, O(num_blocks) in the worst case. A linked chain removes the contiguity requirement but costs a pointer per block and makes reads sequentially dependent.
- **Edge cases.** Empty value. A value that is an exact multiple of the block size. A key that spans blocks. Overwriting with a larger or smaller value. Deleting a missing key. Reopening right after a delete. A device filling up mid-put.

### Alternative design: fixed hash directory with in-place updates plus a WAL
Reserve directory blocks holding `{key_hash → extent}` slots. Updates go **journal first**: append an intent record, write the data, update the directory, mark the journal entry committed. Recovery replays the journal.
- Pros: faster open (no full scan).
- Cons: more code, two writes per update, collision handling. Usually too much for 60 minutes.

### Complexity (log-structured design, B = block size, N = blocks on device, K = live keys)
| Operation | Block I/O | CPU | Notes |
|---|---|---|---|
| `put` | `ceil((hdr+k+v)/B)` writes | O(1) avg index, plus allocation (O(N) worst with a naïve bitmap, O(log N) with a free-extent tree) | |
| `get` | `ceil((hdr+k+v)/B)` reads | O(1) avg | |
| `delete` | 1 write | O(1) avg | |
| open / recover | N reads | O(N) | O(Δ) with checkpoints |
| Memory | — | O(K + N/8 bytes) | index plus bitmap |

**LeetCode equivalents:** none direct. The closest pieces are LC 706 *Design HashMap* (the index) and LC 588 *Design In-Memory File System*. The real skill being tested is storage-engine design: log-structured storage, checksums, and recovery.

### Practice plan (🔍)
1. Write a `FakeBlockDevice` backed by a `bytearray`. Add a `crash()` that drops in-memory state and optionally tears the last write.
2. Write tests first: put/get round-trip; multi-block value; overwrite with a larger then a smaller value; delete then reopen; fill the device until ENOSPC and check old values still read; crash during put and reopen to find the old value.
3. Do it in ~45 minutes with **no AI assistance** and no autocomplete.

---

## C2. OOP / low-level-design coding problem (Python or Go) ✅ (prompt not disclosed)

| Field | Value |
|---|---|
| Reports | (a) Glassdoor, SWE (backend), **Apr 2025**: a "Behavioral & OOP design interview" where you "solve an OOP problem using python or golang". Described as a "fair, but thorough test in Linux and object oriented programming". **"No Leetcode."** The candidate was declined after mixing up Python and Go syntax while nervous. (b) Blind, **Senior SWE**, Nov (likely 2026): the coding round was "more low-level design (LLD) and logic", focused on OOP and the logic of the solution, "not a very hard round". |
| Frequency | 2 reports, 2 platforms |
| Sources | [Glassdoor SWE interviews](https://www.glassdoor.co.in/Interview/Lambda-Software-Engineer-Interview-Questions-EI_IE1349943.0,6_KO7,24.htm) · [Blind](https://www.teamblind.com/post/lambda-senior-software-position-k3fxmqu5) |

**The actual prompts are not public.** Nothing below is a reported Lambda prompt.

What the reports say gets evaluated:
- **OOP structure.** Classes or interfaces, clear responsibilities, extensibility.
- **"Logic of the solution."** Correctness and handling edge cases, not asymptotic tricks.
- **Fluency in one language.** Syntax slips were cited as a reason for rejection.

How to prepare (🔍):
- Practice 45-minute LLD exercises with a small set of entities, state transitions, and a couple of follow-up requirement changes. Infra-flavored practice that fits Lambda's domain:
  - A **GPU/VM instance allocator** across hosts (sizes, placement, release, utilization)
  - An **in-memory job or task runner** (submit, cancel, retries, status, priorities)
  - A **rate limiter or quota manager** per tenant
  - A **reservation system** for capacity over time windows
- **Adjacent practice from another company (⚠️ NOT a Lambda question):** PracHub's [GPU-aware pod scheduler](https://prachub.com/interview-questions/design-a-gpu-aware-pod-scheduler) is attributed to **Together AI**. It asks for `add_node`, `remove_node`, `add_pod`, `schedule_pod`, `remove_pod`, `get_node_utilization`; pods can't be split across nodes; justify best-fit vs first-fit; cover concurrency, idempotency, and rescheduling on node removal. It is a good stand-in for the LLD style reported at Lambda.
- In **Go**: interfaces, struct embedding, error returns (no exceptions), `sync.Mutex` and channels, table-driven tests. In **Python**: `dataclass`, `abc.ABC` / `typing.Protocol`, type hints, `pytest`.

---

## C3. ML coding challenge: fit and optimize a model on COCO (2 hours) ✅

| Field | Value |
|---|---|
| Role | Machine Learning Engineer **Intern** |
| Reported | 2022 |
| Prompt | "a 2 hour technical coding challenge where I had to fit a model to the coco dataset and optimize it" |
| Frequency | 1 candidate report. PracHub's Data Scientist / ML guide FAQ also describes a practical ML task on COCO within 2 hours, probably drawn from the same report. |
| Sources | [Glassdoor ML Eng Intern](https://www.glassdoor.com/Interview/Lambda-Machine-Learning-Engineer-Intern-Interview-Questions-EI_IE1349943.0,6_KO7,39.htm) · [PracHub DS guide](https://prachub.com/interview-guide/lambda-data-scientist-interview-questions-guide-2026) |

Approach (🔍):
1. **Scope early.** Detection, segmentation, or classification on a COCO subset? Which metric (COCO mAP@[.5:.95])? What compute is available?
2. **Start from a pretrained model.** A torchvision detection model (e.g., Faster R-CNN or RetinaNet with a ResNet-50 FPN backbone) or another off-the-shelf detector. Fine-tune on a subset of classes or images to fit 2 hours.
3. **Throughput:** mixed precision (`torch.autocast` with bf16/fp16), `DataLoader(num_workers, pin_memory, persistent_workers)`, larger batches with LR scaling, `channels_last`, optionally `torch.compile`.
4. **Evaluate properly** with `pycocotools` COCOeval on the val split. Report mAP and the speed/accuracy trade-off.
5. **Optimize:** LR schedule (warmup + cosine), augmentation, freezing backbone stages early, image size. Profile to find out whether you are data-loader-bound or GPU-bound.
6. **Narrate trade-offs.** PracHub's practice follow-ups (⚠️ not reported) ask how you would handle heavy overfitting and how you would maximize training throughput on a single GPU.

---

## C. Practice prompts attached to Lambda by prep sites (⚠️ NOT candidate-reported)

The [PracHub Lambda SWE guide](https://prachub.com/interview-guide/lambda-software-engineer-interview-questions-guide-2026) lists these under **"Questions & practice"** ("practice prompts"). It does **not** label them as asked at Lambda. Several are generic multi-tenant SaaS and billing scenarios. Treat them as practice only. Prompts are paraphrased; approaches are condensed and partly my own (🔍).

### P1. Trailing 60-second per-tenant request limit (medium)
- **Prompt:** Cap each tenant at R requests in any trailing 60 s, aggregated across regions and pods, adding <10 ms p99. Peak 30k req/s across 200k tenants, heavily skewed. (a) Exact single-process algorithm, (b) bounded-memory approximation and its worst-case overshoot, (c) behavior when the shared counter store is unreachable.
- **Approach:** (a) A per-tenant deque of timestamps: pop expired entries, admit if `len < R`. O(1) amortized, O(R) memory per tenant. (b) A fixed-window counter can admit about 2R across a window boundary. A sliding-window counter (weighted previous + current) bounds overshoot. A token bucket keeps O(1) state with an explicit burst allowance. (c) Decide fail-open vs fail-closed in advance; rate limits usually fail open. Use one atomic round trip to the shared store (e.g., a Lua script in Redis). Don't split R/N per pod under skew.
- **LeetCode:** LC 359 *Logger Rate Limiter*, LC 362 *Design Hit Counter*.

### P2. Peak concurrent sandbox usage from run intervals (medium)
- **Prompt:** Up to 5M `job_run` rows `(run_id, started_at, finished_at, status, wall_clock_limit_seconds)` for one tenant-day. Report the maximum concurrency, the earliest instant it is reached, and the first `run_id` that would breach cap C. Intervals are half-open `[start, end)`. Nulls: a null start means queued and is ignored; a null end while running is clipped to the window end; status `lost` is clipped to `start + limit`.
- **Approach:** Sweep 2n events sorted by `(time, delta)` with ends (−1) before starts (+1) at equal times, because intervals are half-open. Track the running count. Update the peak only on a strict increase to get the earliest instant. Record the first start that pushes the count above C. O(n log n) time, O(n) space. If input is pre-sorted by start, a min-heap of end times gives O(n log k).
- **LeetCode:** LC 253 *Meeting Rooms II*, LC 1094 *Car Pooling*.

### P3. Paginate an export without skipping rows (easy)
- **Prompt:** `ORDER BY created_at DESC LIMIT 100 OFFSET $n` drops rows when inserts happen during the export. Replace it with constant-cost newest-first paging, and explain why `updated_at` can't be the cursor.
- **Approach:** **Keyset pagination** on `(created_at, id)`: `WHERE (created_at, id) < ($last_ts, $last_id) ORDER BY created_at DESC, id DESC LIMIT 100`. Back it with an index on `(tenant_id, created_at, id)`. OFFSET shifts under inserts and costs O(offset). `updated_at` is mutable, so rows re-enter later pages.

### P4. Idempotent create endpoint that returns a one-time secret (easy)
- **Prompt:** `POST /v1/api-keys` stores only the SHA-256 of the key and returns the plaintext once. Clients retry on timeout. Design idempotency.
- **Approach:** Use an idempotency record unique on `(tenant_id, idempotency_key)`, storing a request fingerprint (method + path + canonical body hash). Insert it **in the same transaction** as the resource (`INSERT … ON CONFLICT DO NOTHING RETURNING`). Same fingerprint and completed: return the stored response. Same fingerprint and in flight: 409 with Retry-After. Different fingerprint: 422. For the secret, either store the response (now a secret at rest) or **don't replay it** and document "list, then revoke and recreate". The second is preferred. Retain records longer than the client's maximum retry window.

### P5. A join that inflates invoice totals (medium, SQL)
- **Approach:** Joining invoices to line items **and** payment attempts creates a fan-out: sum = true total × attempts. Fix it by aggregating each child to invoice grain in CTEs first, then `LEFT JOIN` with `COALESCE` so invoices with zero attempts survive. `SUM(DISTINCT amount)` is wrong because it collapses equal-valued lines.

### P6. Locate a billing reconciliation gap without rescanning 90M events (hard)
- **Approach:** First compare sums bounded by the rollup's `source_max_ingested_at` watermark. A gap above the watermark is late data and becomes an adjustment. Otherwise **bisect by dimension** (day → SKU → workspace → hour) using per-partition checksums. Look for hypothesis signatures: equal and opposite adjacent hours mean an `occurred_at` vs `ingested_at` mix-up; a whole-day shift means a timezone bug; duplicate keys across partitions mean the dedup horizon is too short. Correct with an adjustment line and never mutate a sealed period.

Other one-line practice prompts in the same guide (⚠️): DST-related hourly rollups merging two UTC hours, and "how file descriptors and inode limits affect a high-throughput application" (covered in `03`).

### Prep-site claims about coding style (⚠️ unverified)
- techinterview.org: "LeetCode-medium problems on graphs, heaps, and intervals dressed up as routing or job-placement questions". This **contradicts** the Glassdoor "No Leetcode" report. Still worth covering heaps, intervals, and graph basics in case your team differs.
