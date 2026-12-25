# Swynex Task 03: Retries and deduplication

Built on Task 02. Simulated lead routing with synthetic data. Everything runs on this computer.

## Tools and setup
Python 3.8 or newer, standard library only. Ports 5000 and 50001 must be free.

```bash
python run_demo.py
```
It runs tests T01 to T18, sends the 24 sample records, replays them and overwrites the outputs.
It also deletes `state.db` before and after.

To try by hand, run `python mock_api.py` and `python server.py` in two terminals, then open
`http://127.0.0.1:5000/`. State is kept in `state.db`; delete it to start fresh.

To see dead-letter events, open `http://127.0.0.1:5000/deadletter`. To retry one after fixing the cause:
```bash
curl -X POST http://127.0.0.1:5000/requeue/EVENT-9007
```

## Changes from Task 02
| Task 02 | Task 03 |
|---|---|
| Processed IDs in memory, lost on restart | Stored in SQLite (`store.py`) |
| Failed delivery: sender had to resend | Up to 3 tries, waiting 0.5 s then 1 s |
| Resend could post to CRM twice | Each target is tracked and only the missing one is sent |
| Same ID always "duplicate" | Changed data is reported as a conflict |
| No record of failures | Dead-letter list and manual requeue |

`rules.py` is unchanged. `mock_api.py` gained simulated failures and a call counter for testing.

## How it behaves
- The idempotency key is `event_id`. It is also sent as an `Idempotency-Key` header.
- Network errors, timeouts, HTTP 5xx and 429 are retried. Other 4xx errors are not.
- The try count is saved before each send, so a restart does not reset the limit.
- After an interruption, resending the same event finishes it with the tries that remain.
- Invalid events (422) are not stored, so a corrected version can be sent.

## Assumptions
- `attempt` is the lead's attempt number used by the routing rules (3 escalates). It is separate
  from the 3 delivery tries.
- A conflict is any difference in the five input fields.
- A requeue is a deliberate human action and grants 3 new tries.

## Evidence
`validation-template.csv` (results), `test-summary.txt`, `run-log.txt`, `routed-output.csv`,
`mock-crm-records.json`, `mock-notifications.json`, `Task03-test-results-explained.pdf`.

## Limitations
No authentication. One request at a time, so retry waits block other requests, and parallel
servers are not supported. Delivery is at least once: the receiver must also ignore repeats.
A crash on the last try leads to dead letter even if the receiver got the data. An interrupted
event waits until it is sent again. No random jitter, alerts or expiry of stored state.
