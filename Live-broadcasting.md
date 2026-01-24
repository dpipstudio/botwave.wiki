This page explains how to live broadcast audio via your server or local client.

> [!NOTE]
> This tutorial assumes you have an ALSA loopback card set up on your system.
> If you didn't install it via the installer, follow the update instructions for release [`v1.0.4-zanha`](https://github.com/dpipstudio/botwave/releases/tag/v1.0.4-zanha) or run the installer with the `--alsa` flag.

## Starting a Live Broadcast

To go live, the process is straightforward. Simply type `live` in a BotWave prompt (see [`Main/Basic Usage`](https://github.com/dpipstudio/botwave/wiki/Basic-usage) if you need help). On the **server**, you'll also need to specify the targets. The command optionally takes the same arguments as the `start` command, except it takes no input file or `loop` argument.

### Command Syntax

**Local Client:**
```bash
botwave> live [frequency] [ps] [rt] [pi]
```

**Server:**
```bash
botwave> live <targets> [frequency] [ps] [rt] [pi]
```

**Parameters:**
- `targets` (server only): Client ID, hostname, comma-separated list, or `all`
- `frequency`: FM frequency in MHz (default: 90.0)
- `ps`: Program Service name (default: "BotWave")
- `rt`: RadioText message (default: "Broadcasting")
- `pi`: Program Identification code (default: "FFFF")

**Example:**
```bash
botwave> live 88.5 MyRadio "Live Show" ABCD
```

Once started, you need to send audio to the BotWave ALSA card following the expected properties: **48000 Hz, 2 channels, S16_LE format**.

## Sending Audio to the ALSA Card

This section covers various methods for sending audio data to the BotWave ALSA card.

### Playing a File from the Same Device

While you can broadcast files directly in BotWave, this method is useful for streaming files to clients without storing them on their filesystem.

```bash
aplay -D hw:BotWave,0 yourfile.wav
```

This plays the WAV file into the BotWave card for live transmission.

### Using a Microphone

You'll need a microphone connected to your Linux system.

1. Find your microphone by running:
   ```bash
   arecord -l
   ```

2. Once found, pipe the audio to BotWave:
   ```bash
   arecord -D hw:CARD_NAME_OR_ID,0 -f S16_LE -c 2 -r 48000 | aplay -D hw:BotWave,0
   ```
   Replace `CARD_NAME_OR_ID` with your microphone's card name or number.

### Streaming from Windows PC to Raspberry Pi

This example shows how to stream audio from a **Windows PC** to a Raspberry Pi 3 running the **Local Client**. Both machines need [FFmpeg](https://ffmpeg.org/) installed.

#### Windows PC Setup

1. Install [VoiceMeeter](https://vb-audio.com/Voicemeeter/)
2. Open VoiceMeeter and configure the 3rd section (**VIRTUAL INPUT**):
   - Disable the `>A` button
   - Enable (light up) the `>B` button
3. Set your application/system audio output to `VoiceMeeter Input (VB-Audio Voicemeeter VAIO)`
4. Verify the setup by running:
   ```bash
   ffmpeg -list_devices true -f dshow -i dummy
   ```
   You should see `Voicemeeter Out B1 (VB-Audio Voicemeeter VAIO)` listed.

#### Raspberry Pi Setup

On the Raspberry Pi, run this command and keep it running:
```bash
ffmpeg -f s16le -ac 2 -ar 48000 -i udp://0.0.0.0:5004 -f alsa hw:BotWave,0
```

#### Streaming from Windows

On the Windows PC, run:
```bash
ffmpeg -f dshow -i audio="Voicemeeter Out B1 (VB-Audio Voicemeeter VAIO)" -ac 2 -ar 48000 -f s16le udp://PI_HOST:5004
```
Replace `PI_HOST` with your Raspberry Pi's IP address or hostname.

#### Notes

- Expect latency of approximately 5 seconds depending on your network
- The transmission speed should stabilize around `1x` after a few seconds
- If the speed isn't correct after some time, restart both FFmpeg commands
- Ensure both devices are on the same network for best performance

## Troubleshooting

If live broadcasting isn't working, verify the following:

- **ALSA loopback is installed**: Run the installer with `--alsa` flag if needed
- **Correct audio format**: Ensure your source outputs 48000 Hz, 2 channels, S16_LE
- **Card availability**: Check that the BotWave ALSA card appears in `aplay -l`
- **Network connectivity**: For remote streaming, confirm both devices can communicate on the specified port

For additional help, refer to the [FAQ](https://github.com/dpipstudio/botwave/wiki/FAQ) or open an issue [here](https://github.com/dpipstudio/botwave/issues/new).