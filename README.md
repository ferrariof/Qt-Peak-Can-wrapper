# CanDLL — Simple and free Qt CAN Bus DLL (PEAK-System PCAN)

# Licence : free

Lightweight `qmake` shared library (**Qt 5.14+ / Qt 6.x**) wrapping PEAK-System **PCAN-Basic** via `CanBus`. Binds `PCANBasic.dll` at runtime (no PCAN SDK/`.lib` needed to build).

* **Channels:** `open()` / `close()` (Classic CAN), `openFd()` / `openFdRaw()` (CAN FD)
* **Transmit:** `sendFrame()` (up to 8 B), `sendFdFrame()` (up to 64 B, switchable BRS)
* **Paced TX FIFO:** Deadline-paced writes (default 25 ms, bursts via `setTxBurstPerTick()`) to avoid bus flooding
* **Worker thread:** One `std::thread` handles RX/TX and emits signals without `QTimer`

## Why CanDLL vs. `QtSerialBus`

* **No PCAN SDK at build time:** Loads `PCANBasic.dll` dynamically from the driver install.
* **Built-in TX pacing & bursts:** Queues frames and paces writes on a dedicated thread instead of relying on caller/event-loop timing.
* **Minimal Qt footprint:** Avoids pulling in `QtSerialBus` plugin overhead.

## Quick Start

```cpp
CanBus bus;
QObject::connect(&bus, &CanBus::frameReceived, [](/* frame */) {
    // handle RX frame
});

if (bus.openFd(/* channel, bitrateFd */)) {
    bus.sendFdFrame(/* id, payload, brs */);
}
