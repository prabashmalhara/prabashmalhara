# Prabash Rathnayaka

I'm a final-year Computer Engineering student at the University of Peradeniya in Sri Lanka. I work on embedded systems and networking. My current research asks how much the timing of an industrial Ethernet message varies as it travels through an isolated system.

## EtherCAT on seL4

In our Group 19 research project, I run ARM64 experiments in QEMU using Microkit and the seL4 Device Driver Framework. I study communication between protection domains, timer jitter and raw Ethernet transmission.

Two steps in the network experiment show how we tested the design.

1. **Check transmission.** The [packet capture excerpt](https://github.com/Sahan70-1/ethercat-sel4/blob/sel4-experiments/results/sel4/06-networking/raw-ethernet/packet-analysis.txt) shows a 60-byte Ethernet frame with EtherType `0x88A4` and a recognizable test payload.
2. **Build a protocol request.** The [C client](https://github.com/Sahan70-1/ethercat-sel4/blob/sel4-experiments/tests/sel4/06-networking/valid-datagram/raw_client.c) constructs an EtherCAT broadcast read of the AL Status register at `0x0130`.

These tests show how we construct and transmit frames. Establishing timing guarantees on physical hardware is a separate research question.

## Mountain climber health and GPS tracker

Our [third-year team project](https://github.com/prabashmalhara/e21-3yp-Mountain-Climber-Health-and-GPS-Tracker) connects a climber's wearable sensors and GPS receiver to a basecamp dashboard. An ESP32 sends updates over LoRa so the team can receive location and distress messages outside cellular coverage.

## Summit Gear Portal

[Summit Gear](https://github.com/prabashmalhara/summit-gear-portal) covers the software side of managing field devices. Users register hardware by serial number and access downloads for approved devices. The portal uses Next.js, TypeScript and Supabase.

I'm also learning PyTorch and exploring how to run machine learning models on resource-constrained devices.


[LinkedIn](https://www.linkedin.com/in/prabash-rathnayaka-4072a330a/) |
[Portfolio](https://prabashmalhara.github.io/) |
[Email](mailto:prabashrv2001@gmail.com)
