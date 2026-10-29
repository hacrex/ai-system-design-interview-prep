# Capacity Estimation for AI Systems

Capacity estimates should make assumptions visible and help identify likely bottlenecks. They are not substitutes for benchmarks or load testing.

## Requests per second

```text
average_rps = requests_per_day / 86,400
peak_rps = average_rps × peak_to_average_factor
```

Example: 600,000 requests/day is about 6.94 average requests/second. At a 10× peak factor, the illustrative peak is about 69.4 RPS.

## Concurrency

Little's Law:

```text
in_flight_requests = arrival_rate_per_second × average_time_in_system_seconds
```

At 70 RPS and 3 seconds average time in system, estimated concurrency is 210 requests. Streaming and long-running operations may need separate connection and worker planning.

## Token volume

```text
daily_input_tokens = requests_per_day × average_input_tokens
daily_output_tokens = requests_per_day × average_output_tokens
```

Estimate separately for each model call. A request may cause classification, embedding, reranking, tool selection, and final generation.

## Simplified model cost

```text
daily_cost =
  (input_tokens / 1,000,000 × input_price_per_million)
  + (output_tokens / 1,000,000 × output_price_per_million)
```

Include caching, discounts, retries, embeddings, reranking, storage, networking, telemetry, and other infrastructure separately.

## Storage

```text
retained_storage ≈ daily_ingest × retention_days
```

Then account for indexes, replicas, backups, metadata, compression, and growth. Apply retention and deletion requirements to derived stores as well.

## Self-hosted inference

Do not estimate GPU count from parameter count alone. Consider:
- Model weights and numeric precision
- KV cache and context length
- Concurrent sequences
- Batching strategy
- GPU memory and interconnect
- Target tokens/second and latency
- Model-engine overhead
- Redundancy and failover capacity

Benchmark the chosen model, engine, hardware, and request distribution.

## Best practice

1. State assumptions.
2. Calculate order-of-magnitude demand.
3. Identify the likely bottleneck.
4. Define headroom and failure capacity.
5. Validate with load tests and real telemetry.
