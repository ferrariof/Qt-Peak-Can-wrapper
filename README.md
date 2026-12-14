

# CanDLL — Qt CAN bus DLL (PEAK-System PCAN)

A small C++ shared library (qmake, **Qt 5.14+ or Qt 6.x**) that wraps the
PEAK-System **PCAN-Basic API** and exposes a Qt`CanBus` class:

* `open()` / `close()` — open/close a PCAN channel (Classic CAN)
* `openFd()` / `openFdRaw()` — open a channel in CAN FD mode
* `sendFrame()` — queue a Classic CAN packet (≤ 8 bytes)
* `sendFdFrame()` — queue a CAN FD frame (≤ 64 bytes, BRS switchable)

* TX FIFO + pump — commands are queued and written on a paced deadline
  (default 25 ms per frame, bursts via `setTxBurstPerTick()`), so the bus never
  gets flooded
* RX/TX engine — one internal thread (`std::thread`) drains the RX queue and
  paces the TX FIFO and emits every signal; no `QTimer` is involved, see
  [Two Qt runtimes in one process](#two-qt-runtimes-in-one-process)

The PCAN functions are bound at **run time** from `PCANBasic.dll` (shipped with
the PEAK driver), so the PCAN-Basic SDK/`.lib` is *not* needed to build. The
official `PCANBasic.h` values were verified and a minimal API subset is bundled
in `src/pcanbasic_api.h`.

```

## Prerequisites

1. **Qt 5.14+ or Qt 6.x** (any kit, MSVC or MinGW) with `qmake` in `PATH`.
   CanDLL is always built as a shared library (`CanDLL.dll`). If your kit is Qt
   configured with `-static`, read
   [Two Qt runtimes in one process](#two-qt-runtimes-in-one-process).

2. **PEAK PCAN driver** on every target machine
   ([peak-system.com](https://www.peak-system.com/PCAN-Driver.352.0.html?&L=1));
   
3. A PCAN device (PCAN-USB / PCAN-Pro / PCAN-LAN...).


nmake         
Outputs: `lib/CanDLL.dll` (+ import lib) and `bin/CanTest.exe`
(the example copies the DLL next to itself automatically on Windows).

## Runtime DLLs

| DLL | Provided by | Needed when |
|---|---|---|
| `CanDLL.dll` | this project | always (your app links against it) |
| `Qt6Core.dll` | Qt kit (deploy with `windeployqt`) | always |
| `PCANBasic.dll` | PEAK driver install (`C:\Windows\System32`) | at first `open()` — loaded on demand via `QLibrary`, so CanDLL itself loads fine without a device/driver |

There is **no explicit `LIBS += -lPCANBasic`**: the import library
(`PCANBasic.lib`) is deliberately *not* linked. All `CAN_*` entry points are
resolved at run time with `QLibrary`/`resolve()`, so the project builds with
plain Qt on both MSVC and MinGW, and fails gracefully (with a clear
`errorOccurred()` message) if the driver is missing instead of refusing to
start. See `CanBus::resolveApi()` in `src/canbus.cpp`.

## Two Qt runtimes in one process

`CanDLL.dll` links QtCore into itself. If your application also links QtCore —
the usual case, static or shared — the process holds two QtCore copies.

## Which compiler? (ABI notes)

`CanBus` is a C++ class exported from the DLL (`class CANDLL_EXPORT CanBus`),
so a consumer must match the *toolchain family of the Qt kit it builds against* —
MSVC Qt (`msvc2022_64`) is built with cl.exe, MinGW Qt (`mingw_64`) with g++.
This is Qt's own requirement, not a limitation of PCAN:

* **Either compiler works.** `PCANBasic.dll` is a plain C DLL resolved at run
  time, so no MSVC-only import library is involved anywhere.

* **Do not mix.** An MSVC-built app against a MinGW-built `CanDLL.dll` (or vice
  versa) can crash on the C++ ABI boundary (`QString`, virtuals, name mangling).
  Pick one kit and build Qt, CanDLL and your app with it.

## API summary (`src/canbus.h`)

| Member | Description |
|---|---|
| `bool open(channel, bitrateKbps=500)` | Classic CAN. `channel` = `PCAN_USBBUS1`..16, `PCAN_PCIBUS1`..16, `PCAN_LANBUS1`..16, `usb1`, `pci2`, or raw handle `0x51`. Bit rates 5–1000 kbit/s |
| `bool openFd(channel, nominalKbps=500, dataKbps=2000)` | CAN FD; bit-timing strings are computed automatically (80 MHz clock) |
| `bool openFdRaw(channel, fdBitrateString)` | CAN FD with a raw PEAK string, e.g. `f_clock=80000000,nom_brp=10,nom_tseg1=13,...` |
| `void close()` | Uninitializes the channel, wakes the engine and drops pending commands (the engine thread itself lives until the object is destroyed) |
| `bool sendFrame(id, data, extended=false, rtr=false, immediate=false)` | Queue (or `immediate`: right now) a Classic CAN packet |
| `bool sendFdFrame(id, data, extended=false, bitRateSwitch=true, immediate=false)` | Queue (or `immediate`) a CAN FD frame (channel must be `openFd`) |
| `void txSlot()` | **TX pump slot**: pops up to `txIntervalBurst()` commands and writes them; emits `frameSent(id)`. The engine does the same every `txIntervalMs` — the slot exists for manual/testing use |
| `int pending()` / `void clearTxQueue()` | commands still in the FIFO / discard them |
| `setTxIntervalMs(ms)` / `setTxBurstPerTick(n)` | pump period (25 ms) / commands per tick (1 = max pacing) |
| `void rxSlot()` | **RX slot**: drains the queue with an **adaptive budget** (starts at 200 frames/tick, doubles while the queue is still full, halves back to 200 when it runs dry, ceiling 4000), emits `frameReceived` per frame. The engine does the same every `rxIntervalMs` (default 10 ms) — the slot exists for manual/testing use |
| `int rxBudget() const` | current adaptive drain budget (read-only, for diagnostics) |
| `bool isEngineRunning() const` | is the internal engine thread alive? (false before the first successful `open()`, false after the destructor) |
| `void setFrameHandler(std::function<void(const CanBusFrame &)>)` | plain callback for every received frame, called on the engine thread after `frameReceived()`; the delivery hook to use when a `Qt::DirectConnection` connect is not convenient. `nullptr` disables it |
| `bool filterMessages(from, to, extended)` / `resetQueues()` | HW receive filter / queue reset |
| `setListenOnly(bool)` / `setAutoReset(bool)` | Listen-only mode / bus-off auto reset |
| `openConfigured()` / `openFdConfigured()` | open with the rates from `candll.ini` |
| `saveConfiguration()` | persist this instance's channel + active rates |
| `lastError()`, signals `errorOccurred`, `openChanged`, `frameSent`, `txQueueChanged`, `frameReceived(CanBusFrame)` | diagnostics; every signal is emitted on the engine thread unless your own call produced it (see [Two Qt runtimes in one process](#two-qt-runtimes-in-one-process)) |
| `lastErrorCode()` / `lastErrorStatus()` | machine-readable error: `CanBus::ErrorCode` enum (`NoError`, `Api`, `BadChannel`, `BadParameter`, `NotOpen`, `NotInitialized`, `AlreadyOpen`, `QueueFull`, `Hardware`, `Other`) + the raw `TPCANStatus` bits (`0` for errors not reported by the driver) |

`CanBusFrame` carries `id, data, extended, rtr, fd, brs, esi, errorFrame,
timestampUs` (hardware timestamp in µs) and is registered as a metatype.

## Usage

```cpp
#include "canbus.h"

CanBus can;
// frames arrive on the engine thread: without a receiver/context object this
// overload is a direct connection already
QObject::connect(&can, &CanBus::frameReceived, [](const CanBusFrame &f) {
    qDebug() << "rx" << f.id << f.data.toHex();
});

// with a receiver or context object the type defaults to AutoConnection, so
// name it
QObject::connect(&can, &CanBus::frameReceived, panel, &RxPanel::onFrame, Qt::DirectConnection);

// ... or skip the meta-object system and install a plain callback
can.setFrameHandler([](const CanBusFrame &f) { /* thread-safe sink */ });

// Classic CAN @ 500 kbit/s
if (!can.open("PCAN_USBBUS1", 500))
    qWarning() << can.lastError();
can.sendFrame(0x123, QByteArray::fromHex("1122334455667788"));

// ... or CAN FD 500 kbit/s nominal, 2 Mbit/s data phase
// can.openFd("PCAN_USBBUS1", 500, 2000);
// can.sendFdFrame(0x123, QByteArray(64, '\x5A'));

// later: can.close();
```

Use from another qmake project:

```pro
include($$PWD/../CanDLL/candll.pri)
```

## Rate settings (`candll.ini`, QSettings)

Bit rates and the default channel are persisted in an INI file so a bench
setup survives restarts and can be edited by hand:

```ini
; candll.ini  (next to the executable by default)
[Channel]
name=PCAN_USBBUS1
[Can]
bitrateKbps=500
[CanFD]
nominalKbps=500
dataKbps=2000
```

```cpp
CanBus::saveFdBitrateKbps(500, 2000);   // persist
CanBus::openFdConfigured();             // ... and open from the file
can.saveConfiguration();                // persist this instance's setup
CanBus::setSettingsFilePath("C:/ProgramData/MyApp/candll.ini"); // optional

```
### Interactive console from exaple app

Once open, the example shows a `can>` prompt. Type an id and hex payload:

```
can> 0x1AB DEAD BEEF        :: classic CAN, standard id (id > 0x7FF -> 29-bit)
can> 18DA00F1 02 10 01      :: 29-bit id, bytes separated or not
can> help                   :: usage
can> q                      :: quit (Ctrl+Z also works)
```

Manual sends bypass the TX FIFO (`immediate`), so replies from the ECU show up
right away, printed by the usual `frameReceived` handler. Reception runs on the
`CanBus` engine thread, and `printFrame()` is called there; stdin is read on a
separate thread so typing never blocks reception. Idle for 60 s and the example
exits.
