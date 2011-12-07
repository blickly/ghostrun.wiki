Fill in what we are trying to measure. (A vs B etc etc?)

# Measurements
* Latency vs. phone signal strength
* Latency vs. server load (i.e. fake phones)
* Dropped packets vs. server load

## Methodology
How to measure the latency between two phones?

Potential solutions:

* Compare timestamp of sensing GPS on one phone vs. receiving that sensing on another phone (but this would require fairly accurate time synchronization between phones).
* On a single phone, check roundtrip time with another phone (may require reasoning of concurrent behavior of server to tell when a round-trip has really happened or not).
* Calculate the latency indirectly by summing up various sub-latencies (such as phone-to-server latency, plus server wait latency, etc.)