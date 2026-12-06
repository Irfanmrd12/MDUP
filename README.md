# MDUP

MDUP is an application-layer protocol over UDP that sends the telemetry and the camera images of one IoT device
through a shared cellular uplink. Telemetry travels as acknowledged datagrams, and images travel as paced chunks
that the gateway answers with chunk statistics and a fragment bitmap. The image rate follows the delivery rate and
falls when the queueing delay, or the round trip of the device's own telemetry, rises, so image uploads do not
delay the telemetry of the same device.

This archive holds the final MDUP design evaluated in the manuscript "MDUP: A Modality-Aware Dual-Mode UDP Protocol
with Telemetry-Guided Rate Control for Multimodal IoT Data Delivery over Cellular Uplinks" (Computers and Electrical
Engineering, under review).

## Contents

| File | Content |
|---|---|
| `mdup/client.py` | `MDUP21Client`: telemetry with ACK, resend, and duplication; paced image chunks with bitmap repair; telemetry-guided rate control |
| `mdup/server.py` | `MDUP21Server`: gateway listener, chunk reports, partial-image keep-alive, CSV log |
| `mdup/wire.py` | FCP v4 framing shared by client and server |
| `examples/send_demo.py` | telemetry every 1 s and one image every 30 s |

## Requirements

Python 3.8 or newer, standard library only.

## Quick start

```
python -m mdup.server --bind 0.0.0.0 --port 4432
python examples/send_demo.py --host <gateway address> --port 4432 --image photo.jpg
```

The gateway writes one CSV row per delivered telemetry reading and image, with the latency computed from the
`sent_at` field of the sender, so sender and gateway clocks must agree or be corrected.

## Contact

Irfan Mirda, Department of Informatics, Institut Teknologi Sepuluh Nopember, 7025252024@student.its.ac.id
