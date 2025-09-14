# 🔢 Protocols

Documentation about the protocols is available [here](https://github.com/afska/gba-link-connection/tree/master/docs)!

# ❓ FAQ

## ⚙️ General

### Do I need to include ALL the files in my project?

No, but I'd recommend you to copy the whole thing first and then delete the stuff you don't need. Some libraries depend on others, so check out the `#include`s below the big comment at the top of the file. **All of them require `_link_common.hpp`**.

![dependencies](https://github.com/user-attachments/assets/ce5e068c-6ab1-45ae-99be-8de0389f8b63)

### How do I use multiple libraries in the same project?

Most libraries provide `activate()` and `deactivate()` methods. You must **only enable one at a time**!

If you are using library _A_ and want to switch to library _B_, do the following:

- Call `deactivate()` on _A_.
- Disable all the interrupt handlers you've added.
- Add all the required interrupt handlers of _B_, if needed.
- Call `activate()` on _B_.

When these methods aren't available, look for a `reset()` method. If there isn't one, the library just resets itself after usage.

### I'm using libtonc and these libraries disconnect like crazy!

The interrupt handler provided by libtonc has a bug where it sometimes misses interrupts. I'd recommend using the one in [libugba](https://github.com/AntonioND/libugba), like *gba-link-connection* examples do.

### How do I use these libraries with the [Butano](https://github.com/GValiente/butano) engine?

Check out the [LinkUniversal_real](https://github.com/afska/gba-link-universal-real) example code, which uses _Butano 18.8.0_.

Note that the engine already has an integrated multiplayer handler based on an old version of 👾 _LinkCable_.

### Why do some libraries use random numbers?

To prevent livelocks in their protocols, mostly. You can set your own RNG seed in `Link::randomSeed`.

## 🌎 LinkUniversal

### How does this work?

This library alternates between _Link Cable_ and _Wireless Adapter_ modes to achieve a working connection as fast as possible. When using the _Wireless Adapter_, it automatically handles the room creation with a simple _autopairing_ logic, so users don't have to 'host' or 'join' rooms.

### ...Autopairing is nice, but we have zero control over who reaches who!

Well, you *can* implement a room list and host/join logic in your game using 📻 _LinkWireless_. Then, if you prefer to continue using 🌎 _LinkUniversal_, you can **switch** to it:

```cpp
linkWireless->deactivate(false); // (false = don't turn off the adapter)
// disable LinkWireless ISRs here
// enable LinkUniversal ISRs here
linkUniversal->setProtocol(LinkUniversal::Protocol::WIRELESS_RESTORE_EXISTING);
linkUniversal->activate();
do { linkUniversal->sync() } while (!linkUniversal->isConnected());
```

### How can I do platform-specific stuff?

The library provides the `getLinkCable()` and `getLinkWireless()` methods to retrieve the internal instances. Use responsibly! You can break everything!

### Why is sending `0` or `0xFFFF` not allowed?

Because 👾 _LinkCable_ doesn't allow it, and if I allowed it here, it wouldn't be so Universal, right? That said, you can always use `getLinkWireless()->send(...)` and send any 16-bit word in wireless mode.

### Why do I have packet loss?

You shouldn't, so please check:

- that [your interrupt handler doesn't miss interrupts](https://github.com/afska/gba-link-connection/wiki#im-using-libtonc-and-these-libraries-disconnect-like-crazy).
- that `LINK_CABLE_ISR_SERIAL` is called on time, when using a _Link Cable_, since it's time-sensitive. That means, be careful with DMA usage (which stops the CPU), and write short interrupt handlers. Alternatively, you can activate nested interrupts by setting `REG_IME=1` at the start of your handlers, but beware of race conditions!
- that the `retransmission` option is enabled, when using a _Wireless Adapter_.
- that you empty your message queue (aka `canRead(...)` returns `false`) before every new `sync()` call.
- that `LINK_CABLE_QUEUE_SIZE` and `LINK_WIRELESS_QUEUE_SIZE` are large enough.
- that the return value of `didQueueOverflow()` is always `false`. If true, it means the internal queue lost messages at some point.

### How can I improve performance?

- 👾 _LinkCable_ shouldn't eat too much CPU (like ~5%) in any normal usages.
- 📻 _LinkWireless_, in its default configuration, takes ~5% when placing ISR code in IWRAM and ~10% when in ROM, though this depends on a lot of factors like send interval, number of players, retransmission/forwarding options, etc.

You can use the `LinkUniversal_stress.gba` and `LinkWireless_prof_*.gba` roms to check how many cycles ISRs consume per frame.

These compile-time constants could affect performance significantly:
- `LINK_WIRELESS_PUT_ISR_IN_IWRAM_*`
- `LINK_WIRELESS_MAX_SERVER_TRANSFER_LENGTH`

## 📻 LinkWireless

### How can I "close" a room so other people can't join?

If the room reaches its maximum number of allowed players, this is done automatically. If you want to implement a screen where players join the room waiting for others until everyone is ready, and then close the server, you can do it by calling `closeServer()`.

### If a player leaves the game, how can it re-enter?

By design, if a player disconnects, the room is terminated and the game ends. The hardware allows reconnections though, since it has a slot system where -for example- players `2` and `4` can be connected but `3` is offline, but you'd have to implement it yourself using 🔧📻 _LinkRawWireless_ (and lose most of the features that 📻 _LinkWireless_ handles for you like _retransmission_, or _forwarding_).

### What if I want to implement a reconnection system?

🌎 _LinkUniversal_'s autopairing can be very handy here, but keep in mind that player IDs are not preserved. You'd need to build a system where each player has a sticky ID, independent from the assigned hardware ID.

## 💻 LinkCableMultiboot / 📡 LinkWirelessMultiboot

### What's the difference between the sync and async versions?

The sync version is simpler (with one method call you can send the whole ROM and get the result), but blocks the system until completion. It also uses the _MultiBoot SWI_, which prevents music from being played easily since it requires DMA to be disabled. The async version is what games probably want: it's slower, but allows animations and music to be played.

### Where can I get example code for the async versions?

Check out the [LinkUniversal_real](https://github.com/afska/gba-link-universal-real) example code.

### How do I maintain the wireless room alive when sending a multiboot program?

Both sync and async versions of the library have a `keepConnectionAlive` configuration option that keeps the _Wireless Adapter_ alive after the transfer is completed. Then, when the others boot the received ROM, they can call `linkWireless->restoreExistingConnection()` to initialize 📻 _LinkWireless_ from the existing connection. The same is possible in 🌎 _LinkUniversal_ using the `LinkUniversal::Protocol::WIRELESS_RESTORE_EXISTING` protocol.

Remember that the other consoles need some time to boot the game, so it's recommended to use high timeouts at first. Once everyone sends messages indicating they are alive, you can set a tighter timeout with `linkWireless->config.timeout` and call `linkWireless->resetTimeout()`.

### How do I know if a ROM was booted via _Link Cable_ or _Wireless Adapter_?

On boot, you can check check `LinkWireless::isWirelessMultibootRom()`.