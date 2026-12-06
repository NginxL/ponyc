## Speed up scheduling actors

Sending a message to an actor that has no other messages waiting is faster. In our message-passing benchmarks where most messages go to such an actor, throughput rose 2–8% on x86-64 and 4–5% on a Raspberry Pi 4 (64-bit Arm). In our benchmark where each actor usually has several messages waiting, throughput dropped 2–6% on x86-64.
