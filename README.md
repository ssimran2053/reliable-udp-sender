# Reliable UDP File Sender (Java 21)

A file sender that delivers a file byte-for-byte over plain UDP, through a proxy that can drop, delay, jitter and reorder packets. Reliability and pacing are handled entirely in the sender. It uses a sliding window with cumulative ACKs, adaptive retransmission timeouts (Jacobson/Karels RTT estimation with Karn's rule), and TCP Reno-style congestion control (slow start, congestion avoidance, fast retransmit on three duplicate ACKs, and exponential timeout backoff).

Case study with design notes and trace analysis: **https://ssimran2053.github.io/projects/reliable-udp.html**

## What I built vs. what was provided

This was Project 2 in CSC 138 (Computer Networks). The course supplied a starter environment, and I implemented the sender's protocol logic.

| Part | Author |
|---|---|
| `sender.java`: send loop timer check (`sendStep`), window fill (`fillWindow`), ACK classification (`handleAck`), advancing/duplicate ACK handling, timeout handling, congestion window growth (`applyAckCredits`), and RTT/RTO estimation (`updateRtt`) | **Me** |
| `sender.java`: socket I/O helpers (`transmitFirst`, `retransmit`), the ACK reader thread, lock and sleep placement, segmenting and wire format, and log formats | Provided starter |
| `receiver.java` (Go-Back-N receiver, verifies MD5), `proxy.java` (network impairment), `test-transfer.sh` | Provided starter |
| `testdata/*.bin` | Provided test inputs |

## Requirements

- Java 21 or newer (the files run directly with `java --source 21`, so there's no build step)
- Bash (for the test harness)

## Run it

```bash
git clone https://github.com/ssimran2053/reliable-udp-sender.git
cd reliable-udp-sender

# Clean path
bash test-transfer.sh testdata/long.bin --delay-ms 15

# Drop the first copy of segment 1 (exercises timeout + Karn's rule)
bash test-transfer.sh testdata/medium.bin --delay-ms 15 --drop-data-once 1

# 10% random DATA loss (exercises fast retransmit and timeouts)
bash test-transfer.sh testdata/long.bin --delay-ms 15 --data-loss 10

# Window of 1 (stop-and-wait) vs. 32
MAX_WINDOW=1  bash test-transfer.sh testdata/medium.bin --delay-ms 15
MAX_WINDOW=32 bash test-transfer.sh testdata/long.bin --delay-ms 15
```

Each run starts a fresh receiver and proxy on random local ports, sends the file, and prints `PASS` only if the received file matches the input exactly (`cmp`). The temporary directory it prints holds `sender.log`, which has the full event trace.

To run the pieces by hand:

```bash
java --source 21 receiver.java 9000 ./output
java --source 21 proxy.java --listen-port 9001 --receiver-host 127.0.0.1 --receiver-port 9000 --data-loss 10
java --source 21 sender.java 127.0.0.1 9001 testdata/long.bin --max-window 8
```

## Sample output

Segment 1 is dropped once. The timeout doubles the RTO and resets `cwnd`. The ACK for the retransmitted segment has no `rtt=` field, because Karn's rule discards that sample:

```
ACK ack=0 rtt=56.245
RTT sample=56.245 estimated=56.245 deviation=28.123 timeout=168.735
CWND cwnd=2 ssthresh=64 phase=slow_start
SEND seq=1 size=1000
SEND seq=2 size=1000
DUP_ACK ack=0 count=1
TIMEOUT base=1 resending=2 rto_before=168.735 rto_after=337.471
CWND cwnd=1 ssthresh=2 phase=slow_start
RESEND seq=1 reason=timeout
RESEND seq=2 reason=timeout
ACK ack=1
...
STATS segments_sent=8 retransmissions=2 dup_acks=1 timeouts=1 final_cwnd=4 avg_rtt=37.036 total_time=407.082
```

Full traces from these runs are in [`sample-logs/`](sample-logs/).

## Results (48,000-byte file, 15 ms one-way proxy delay, max window 8)

| Condition | Result | Retransmissions | Dup ACKs | Timeouts | Time (ms) |
|---|---|---|---|---|---|
| Clean | PASS | 0 | 0 | 0 | 468 |
| Clean, max window 32 | PASS | 0 | 0 | 0 | 338 |
| 20% ACK loss | PASS | 0 | 0 | 0 | 422 |
| 10% DATA loss | PASS | 24 | 17 | 6 | 1,963 |
| 10 ms jitter + 20% reorder | PASS | 37 | 28 | 12 | 3,349 |

Losing 20% of ACKs costs nothing, because each later cumulative ACK covers the lost ones. Jitter does more damage than 10% loss, because the receiver discards out-of-order segments. The case study explains this in more detail.

## Files

```
sender.java          sender (protocol logic is my work, see table above)
receiver.java        provided Go-Back-N receiver
proxy.java           provided lossy/delaying UDP proxy
test-transfer.sh     provided end-to-end harness
testdata/            input files (0 B, 777 B, 1,001 B, 8 KB, 48 KB)
sample-logs/         sender traces from the runs above
```
