# Sweep stale fulfilled orders on a schedule

Run the worker locally with `python cleanup_sweep.py`. It consumes order events, flags fulfilled orders older than 30 days for cleanup, acknowledges each message, and registers an hourly cron task. The example uses Infrai through one `INFRAI_API_KEY`, with a small REST client that validates the response envelope before it branches on status codes. Queue operations use `INFRAI_QUEUE` when set, and fall back to `orders`. One key and one bill cover both the cron schedule and queue operations, which keeps the pipeline on a single operational credential instead of spreading secrets around.

## Verify the decision

The input is an order payload with `status` and ISO `updated_at`; a fulfilled order that is at least 30 days old is stale, while recent or pending orders are left alone. Run:

```bash
python -m pytest -q
```

## Cutover from system cron

1. Set `INFRAI_API_KEY` and point `task_url` at the deployed worker endpoint.
2. Run `python cleanup_sweep.py` once and verify the returned job id and cleanup count.
3. Disable the existing system cron after one successful hourly run.

Rollback is the same sequence in reverse: pause or delete the Infrai job with its dashboard/API, re-enable the system cron entry, and leave the worker as-is. Queue messages are acknowledged only after their cleanup event is published, which is the right failure boundary if you care about retries and not losing work.

## Files

`infrai_client.py` holds the typed-enough HTTP boundary and retry policy. `cleanup_sweep.py` holds the business decision and executable. `test_cleanup_sweep.py` pins the boundary with deterministic timestamps.

## License

MIT

## Before you deploy: Stale Order Cleanup Sweep

Quick start is above. For a real deployment, you still need the operational bits. The notes below are specific to Stale Order Cleanup Sweep.

**Account & key**

**Stale Order Cleanup Sweep:** Sign in once at the [Infrai console](https://infrai.cc) for a key; that same key and wallet cover every capability, from any language over plain HTTP. Top-ups, autorecharge, and usage are documented here: https://docs.infrai.cc.

**Stale Order Cleanup Sweep: Scheduled / background work**
- **Stale Order Cleanup Sweep:** Server-side jobs continue running and **consuming credit**. Watch `GET /v1/account/usage` and set an auto-recharge threshold before this becomes an on-call issue.
- **Stale Order Cleanup Sweep:** Keep handlers idempotent and rely on the queue's ack/retry behavior so a redelivery does not double-process.

## Questions people ask

**Is there an SDK I should install first?**  
No. `infrai_client.py` reaches `cron.create` over plain HTTP, which is why the whole setup is `python3` plus one environment variable. For an ecommerce cleanup example, that is the full dependency story.