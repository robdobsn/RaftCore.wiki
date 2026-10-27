# Registering as a Data Source

> How a SysMod publishes state — JSON or binary — through the [StatePublisher](RaftStatePublisherSysMod) and the rate / trigger / change-detection machinery that drives it.

A *data source* is a (SysMod, topic) pair that supplies bytes whenever the StatePublisher decides a publication is due. Each registration provides two callbacks:

- A **message generator** that fills a `CommsChannelMsg` with the payload — typically a JSON string but it can be arbitrary binary.
- A **state detector** that returns a small *hash* of the current state, used by the StatePublisher to suppress unchanged publications.

A subscriber (BLE / WebSocket / MQTT / file / serial client) then asks for one of these topics at a chosen rate and trigger mode, and the StatePublisher invokes the registered callbacks at the right times.

This page documents the API, the threading and lifetime rules, the change-detection contract, and the binary (`devbin`) format used by the device system.

---

## API

```cpp
// Type aliases (RaftSysMod.h)
typedef std::function<bool(uint16_t topicIndex,
                           CommsChannelMsg& msg)>          SysMod_publishMsgGenFn;
typedef std::function<void(uint16_t topicIndex,
                           std::vector<uint8_t>& stateHash)> SysMod_stateDetectCB;
```

```cpp
// Registration helper on the SysManager (the most common entry point)
uint16_t SysManagerIF::registerDataSource(const char* sysModName,
                                          const char* pubTopic,
                                          SysMod_publishMsgGenFn msgGenCB,
                                          SysMod_stateDetectCB   stateDetectCB);
```

`registerDataSource` finds the SysMod called `sysModName` and forwards the registration. The most common pattern is for a SysMod to register itself in `setup()` (or `postSetup()`); the SysMod name is `_modName` / `modName()`. The destination SysMod is normally `"Publish"` (the StatePublisher), which is the only SysMod in standard Raft applications that handles publish topics.

| Parameter | Notes |
|---|---|
| `sysModName` | Target SysMod that owns publish topics. Almost always `"Publish"`. |
| `pubTopic` | The topic clients will subscribe to. **Case-sensitive.** Examples: `"devjson"`, `"devbin"`, `"MyStatus"`. |
| `msgGenCB` | See [Message generator callback](#message-generator-callback). |
| `stateDetectCB` | See [State-detection callback](#state-detection-callback). May be left as a no-op if you never want change-based suppression. |
| return | The allocated `topicIndex` for this topic, or `UINT16_MAX` on failure. The same index is passed to both callbacks on every invocation. |

The same topic can be re-registered later — subsequent calls **replace** the callbacks but keep the existing `topicIndex` (so binary publishers do not need to renumber their envelopes).

---

## Message generator callback

```cpp
bool msgGenCB(uint16_t topicIndex, CommsChannelMsg& msg);
```

The StatePublisher gives you a pre-prepared `CommsChannelMsg` (with channel ID, protocol and message-type already set up for a publish) and asks you to fill its buffer.

Two common ways to fill it:

```cpp
// JSON payload — copy from a String
String json = getStatusJSON();
msg.setFromBuffer((const uint8_t*)json.c_str(), json.length());
return true;

// Binary payload — copy from a vector
std::vector<uint8_t> bin = getStatusBinary();
msg.setFromBuffer(bin.data(), bin.size());
return true;
```

Return `false` (or fill an empty buffer) to indicate that no message should be sent on this cycle. The StatePublisher will skip the send and try again at the next interval.

`topicIndex` is the value returned from `registerDataSource`. If you register the same callback against several topics, use it to discriminate. If you register only one topic, you can ignore it.

---

## State-detection callback

```cpp
void stateDetectCB(uint16_t topicIndex, std::vector<uint8_t>& stateHash);
```

The StatePublisher passes an empty vector and asks you to *append* enough bytes to uniquely characterise the state that determines what `msgGenCB` would produce. After the call:

- The vector is compared against the last hash recorded for this subscription.
- If they differ, the publication is considered dirty and is sent (when triggered by change or time-or-change).
- If they match, no publication is sent on this cycle for change-based subscribers; time-based subscribers send anyway.

Properties:

- The hash does **not** need to be cryptographic. Any deterministic, compact summary works — concatenated bytes, a CRC, a simple XOR of relevant counters, etc.
- It does need to be cheap to compute, because it runs **on every check tick** for every active subscription. The StatePublisher tracks the slowest hash function for diagnostics; aim for tens of microseconds.
- It must depend only on what `msgGenCB` actually emits. Hashing fields you do not publish causes spurious sends; failing to hash fields you do publish causes missed updates.
- The same byte length is not required across calls — the comparison is byte-vector equality.
- An empty vector compares equal to a previous empty vector. If you literally have nothing to publish, return without appending and the publication will stay quiet.

If you don't need change suppression (e.g. you publish a heartbeat at a fixed cadence), supply a callback that simply does nothing — the subscription will then be driven solely by the time trigger.

---

## Trigger types and rate / minMs

Subscriptions choose how the two callbacks combine. The trigger is set in [StatePublisher settings](RaftStatePublisherSettings) (config) or by client request:

| Trigger | What fires a send |
|---|---|
| `time` (`TRIGGER_ON_TIME_INTERVALS`) | The next `1 / rateHz` interval has elapsed. The hash callback may still run (for stats) but its result is ignored. |
| `change` (`TRIGGER_ON_STATE_CHANGE`) | The hash differs from the previous one **and** at least `minTimeBetweenMsgsMs` has elapsed since the last send. Set `minMs` to throttle bursty change sources. |
| `timeorchange` (`TRIGGER_ON_TIME_OR_CHANGE`, default) | Either of the above. Most common — gives you a periodic heartbeat plus immediate notification on real changes. |

`rateHz` is the *check* rate (how often the StatePublisher loops over the subscription). For `time`, every check produces a send; for `change` / `timeorchange`, sends happen only when warranted, so an aggressive `rateHz` does not flood quiet topics.

A subscription can also be created programmatically from a SysMod, by calling `createSubscription` on the StatePublisher SysMod (`Publish`):

```cpp
RaftSysMod* pStatePublisher = getSysManager() ? getSysManager()->getSysMod("Publish") : nullptr;
if (pStatePublisher)
    pStatePublisher->createSubscription("MyStatus",
                   channelId,        /* uint32_t */
                   /*rateHz*/ 5.0,
                   TRIGGER_ON_TIME_OR_CHANGE,
                   /*minMs*/ 100);
```

See `RaftSysMod::createSubscription` (the base implementation does nothing and returns `false`; StatePublisher implements it). The topic name must match a registered data source. Unlike a client's subscription, it is kept while the channel has no connection and publishes once it connects (RaftSysMods versions after 1.29.0).

---

## Threading and lifetime

Both callbacks are invoked from the StatePublisher's `loop()` context (i.e. the SysManager's loop thread, the same one that calls every SysMod's `loop()`). Implications:

- They must return quickly — the SysMod cooperative model is documented under [Writing SysMods](SysMods#writing-sysmods). A slow generator or hash starves every other SysMod.
- They must not block on I/O, file system, network or long mutexes. If your data is produced by another thread, capture it under a short critical section into a per-SysMod cache and let the callback read the cache.
- They are **not** called concurrently with each other for the same topic, and never re-entered.
- They run on the same thread as your SysMod's `setup()` / `loop()`, so any data you maintain in plain members is safe to read from the callbacks without synchronisation **as long as** other threads don't write to it. If a producer thread updates the source data, protect it with a mutex or use atomics for the small primitive fields the hash and message read.
- Captures in lambdas (e.g. `[this]`) are fine. Make sure the SysMod outlives the StatePublisher — in practice both live for the lifetime of the application.

If you re-register a topic at runtime (e.g. on configuration change), the StatePublisher swaps the callbacks atomically with respect to its own loop — but you must still ensure that anything captured by the *old* lambda is not destroyed while the StatePublisher might still hold it. Re-registering with the same `[this]` capture is the safe pattern.

---

## Worked example — JSON publish

```cpp
class MySysMod : public RaftSysMod
{
public:
    MySysMod(const char* pModuleName, RaftJsonIF& sysConfig)
      : RaftSysMod(pModuleName, sysConfig) {}

    void setup() override
    {
        getSysManager()->registerDataSource("Publish", "MyStatus",
            // msgGenCB
            [this](uint16_t /*topicIndex*/, CommsChannelMsg& msg) {
                String json = getStatusJSON();
                msg.setFromBuffer((const uint8_t*)json.c_str(), json.length());
                return true;
            },
            // stateDetectCB
            [this](uint16_t /*topicIndex*/, std::vector<uint8_t>& stateHash) {
                getStatusHash(stateHash);
            });
    }

private:
    uint16_t _value = 0;

    String getStatusJSON() const {
        return "{\"value\":" + String(_value) + "}";
    }

    void getStatusHash(std::vector<uint8_t>& stateHash) const {
        stateHash.push_back(uint8_t(_value & 0xff));
        stateHash.push_back(uint8_t((_value >> 8) & 0xff));
    }
};
```

A subscriber requesting `MyStatus` with `trigger=timeorchange`, `rateHz=10`, `minMs=50` will receive a publication immediately after `_value` changes (rate-limited to no faster than 50 ms apart) and at least every `1/10` of a second otherwise.

---

## Worked example — binary publish (`devbin`)

The DeviceManager registers two topics in its `postSetup()`: `devjson` (text) and `devbin` (binary). The binary path is the higher-throughput option used by BLE clients to receive raw device records. The pattern below is what production binary publishers look like:

```cpp
// In DeviceManager::postSetup()
getSysManager()->registerDataSource("Publish", "devbin",
    [this](uint16_t topicIndex, CommsChannelMsg& msg) {
        std::vector<uint8_t> binaryData = getDevicesDataBinary(topicIndex);
        msg.setFromBuffer(binaryData.data(), binaryData.size());
        return true;
    },
    [this](uint16_t topicIndex, std::vector<uint8_t>& stateHash) {
        return getDevicesHash(stateHash);
    });
```

Two practical points:

- **Use `topicIndex` in the envelope.** The DeviceManager prepends a three-byte header — `0xDB` (magic / version), `topicIndex` (or `0xFF` if it overflows a byte), and a per-topic sequence counter — so the receiver can demultiplex multiple binary streams sharing one channel.
- **Pre-reserve.** `vector::reserve(N)` before filling avoids repeated reallocations inside the hot publish path.

For the receiving end of `devbin`, see [Device Data Publishing](DeviceDataPublishing).

---

## Tips and pitfalls

- **Publish only what you need.** A topic that always emits the same 3 KB blob blocks BLE updates for everyone else. Split into multiple topics with focused payloads if subscribers need different views.
- **Match hash granularity to publish granularity.** Hashing only `temperature` while publishing `{temperature, humidity}` will miss humidity-only changes. Conversely, hashing both when only `temperature` is in the payload causes phantom sends.
- **Don't allocate large buffers inside the callbacks repeatedly.** For binary topics, keep a member `std::vector<uint8_t>` and `clear()` it at the top of `msgGenCB` so the heap allocation is amortised.
- **Topic names are case-sensitive.** `MyStatus` and `mystatus` are different topics.
- **Subscriptions must reference an existing topic.** The StatePublisher only services topics whose data source has been registered. Subscribing to an unregistered topic silently produces no publications. Order: register data source first, then accept subscriptions.
- **Topic index can change across reboots** but is stable within a run. Don't persist it.

---

## See also

- [StatePublisher SysMod](RaftStatePublisherSysMod) and [its settings](RaftStatePublisherSettings) — config-driven topics, trigger modes and subscription configuration.
- [Device Data Publishing](DeviceDataPublishing) — the device system's `devjson` / `devbin` topics in detail.
- [Comms Channels](CommsChannels) — how the produced `CommsChannelMsg` reaches a subscriber over BLE / WebSocket / serial.
- [SysMods](SysMods#publishing-and-state-detection) — where this fits in the SysMod interface.
- Source: [`RaftSysMod.h`](https://github.com/robdobsn/RaftCore/blob/main/components/core/SysMod/RaftSysMod.h), [`StatePublisher.cpp`](https://github.com/robdobsn/RaftSysMods/blob/main/components/StatePublisher/StatePublisher.cpp).
