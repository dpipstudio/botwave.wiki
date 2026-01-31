## Welcome to BotWave 0/

Hello, radio enthusiast! 👋 You've just arrived at the home of **BotWave**, a distributed FM broadcasting system for Raspberry Pi.

BotWave can run on a single Pi by itself, or sync multiple Pis from a central server to broadcast audio together. It's powerful, but don't worry, you don't need to understand everything at once. Take your time, explore, and have fun !

### How BotWave Works

BotWave comes in three flavors:

* **Server Unit (SU):** Coordinates multiple clients
* **Client Unit (CU):** Receives instructions and broadcasts audio
* **Standalone Instance (SI):** Runs independently on one Pi

Here's a quick visual:

```
          ┌─────────────┐
          │ Server Unit │
          │     (SU)    │
          └─────┬───────┘
                │ syncs
       ┌────────┴────────┐
       │                 │
 ┌───────────┐     ┌───────────┐
 │ Client 1  │     │ Client 2  │
 │   (CU)    │     │   (CU)    │
 └───────────┘     └───────────┘


                ...
       ┌────────┴────────┐
       │ Standalone (SI) │
       └─────────────────┘
```

---

### What You Can Do

- Broadcast FM audio
- Sync multiple devices
- Process SSTV signals
- Use RDS features
- Connect remotely
- And much more!

---

### Important Notes

- FM transmission may be illegal in your area. Be responsible.
- Only Raspberry Pi 0->4 are supported. Pi Pico and Pi 5 are incompatible.


### Next Steps
If you're new, we recommend **starting with the setup guide** ([`Main/Setup`](https://github.com/dpipstudio/botwave/wiki/Setup)). 