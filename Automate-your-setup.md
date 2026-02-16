This page will guide you through automating your BotWave setup using handlers and systemd services. Automation allows you to execute commands on specific events and ensure BotWave starts automatically on system boot.

> [!NOTE]
> Before following this guide, make sure you've completed the [`Base/Setup`](https://github.com/dpipstudio/botwave/wiki/Setup) and are familiar with [`Main/Basic Usage`](https://github.com/dpipstudio/botwave/wiki/Basic-usage).

## What Can You Automate?

BotWave supports two main types of automation:

1. **Event-based automation**: Execute commands when specific events occur (handlers)
2. **System startup automation**: Start BotWave automatically when your system boots (autorun)

## Event-Based Automation with Handlers

Handlers are scripts that execute commands automatically when certain events occur. They're perfect for creating automated workflows without manual intervention.

### Understanding Handlers

Handlers are text files containing commands that run when specific events trigger them. Each handler is stored in the handlers directory (default: `/opt/BotWave/handlers`) and follows specific naming conventions.

### Handler Naming Conventions

Handler files must start with specific prefixes based on when they should execute:

**Server Handlers** (for `bw-server`):
- `s_onready` - Runs when the server has fully started
- `s_onstart` - Runs when a broadcast starts on any client
- `s_onstop` - Runs when a broadcast stops on any client
- `s_onconnect` - Runs when a client connects to the server
- `s_ondisconnect` - Runs when a client disconnects from the server
- `s_onwsjoin` - Runs when someone connects via WebSocket remote shell
- `s_onwsleave` - Runs when someone disconnects from WebSocket remote shell

**Local Client Handlers** (for `bw-local`):
- `l_onready` - Runs when the local client has fully started
- `l_onstart` - Runs when a broadcast starts
- `l_onstop` - Runs when a broadcast stops

**File Extensions**:
- `.hdl` - Standard handler (shows log messages for each command)
- `.shdl` - Silent handler (no log messages, useful for no logs pollution)

> [!TIP]
> Handler prefixes determine WHEN they run, while extensions determine HOW they log. Choose wisely based on your needs!

### Handler File Format

Each handler file contains one command per line. Here's what you need to know:

- Each line is a separate command
- Empty lines are ignored
- Lines starting with `#` are comments and are ignored
- Commands use the same syntax as you would type in the BotWave prompt

**Example handler file** (`s_onready.hdl`):
```plaintext
# This runs when the server starts
list
< echo "BotWave Server is ready!"
```

**Example silent handler** (`s_onconnect.shdl`):
```plaintext
# Log connection without cluttering output
< echo "[$(date)] Client connected" >> /var/log/botwave.log
```

### Environment Variables

When a handler executes, BotWave injects context as environment variables. These are available to any shell command or script called from within the handler.

#### Always Available (System Info)
These variables describe the machine running the handler:

| Variable | Description |
|---|---|
| `BW_SYSTEM_HOSTNAME` | Hostname of the machine running BotWave |
| `BW_SYSTEM_MACHINE` | Machine architecture |
| `BW_SYSTEM_SYSTEM` | OS name |
| `BW_SYSTEM_PROTO` | Protocol version |
| `BW_UPLOAD_DIR` | Upload directory path |
| `BW_HANDLERS_DIR` | Handlers directory path |
| `BW_WS_PORT` | WebSocket port (`0` if unset) |
| `BW_PASSKEY_SET` | `true` or `false` |

#### Event-specific variables

| Event | Extra variables |
|---|---|
| `l_onstart` / `s_onstart` | `BW_BROADCAST_FILE`, `BW_BROADCAST_FREQ` |
| `l_onstop` / `s_onstop` | `BW_BROADCAST_FILE` |
| `s_onconnect` / `s_ondisconnect` | `BW_CLIENT_ID`, `BW_CLIENT_HOSTNAME`, `BW_CLIENT_MACHINE`, `BW_CLIENT_SYSTEM`, `BW_CLIENT_PROTO`, `BW_CLIENT_CONNECTED_AT` |

> [!NOTE]
> For server events `s_onconnect` and `s_ondisconnect`, the `BW_CLIENT_*` variables refer to the remote client that connected/disconnected, while `BW_SYSTEM_*` variables always refer to the server itself.


### Variable Interpolation

Commands inside handlers support `{VAR}` syntax, which is resolved against the current environment before execution. This lets you use environment variables directly in BotWave commands, not just in shell calls.

```plaintext
# Use the broadcast file name directly in a BotWave command
> echo "Now playing: {BW_BROADCAST_FILE} on {BW_BROADCAST_FREQ} MHz"

# Kick a client by name using the injected client hostname
kick {BW_CLIENT_HOSTNAME} "Kicked by handler"
```

> [!NOTE]
> `{VAR}` interpolation only applies to commands run from handlers. Commands sent via the WebSocket remote shell are **not** interpolated for security reasons.

### Creating and Managing Handlers

BotWave includes `bw-nandl`, a built-in handler editor and validator. It's the recommended way to create and manage handlers.

#### Creating a New Handler

```bash
sudo bw-nandl s_onready.hdl
```

This will:
1. Open a text editor for you to write commands
2. Validate your handler file when you save and exit
3. Save it to the handlers directory

#### Listing All Handlers

```bash
sudo bw-nandl list
```

This shows all handlers in your handlers directory.

#### Viewing Handler Contents

```bash
sudo bw-nandl show s_onready.hdl
```

#### Editing an Existing Handler

```bash
sudo bw-nandl open s_onready.hdl
```

> [!TIP]
> `bw-nandl` automatically uses `/opt/BotWave/handlers/` if you don't provide a full path. You can also specify a full path: `sudo bw-nandl /path/to/myhandler.hdl`

### Viewing Handlers from BotWave

You can also manage handlers from within BotWave using the `handlers` command:

```bash
# List all handlers
botwave> handlers

# Show commands in a specific handler
botwave> handlers s_onready.hdl
```

### Practical Handler Examples

Here are some real-world examples to inspire your automation:

#### Example 1: List all clients when a new one connects

**File**: `s_onconnect.shdl`
```plaintext
# simple message
> echo "New client connected, listing all clients..."
list
```

#### Example 2: Log All Broadcasts

**File**: `s_onstart.shdl`
```plaintext
# Silently log every broadcast start
< echo "[$(date)] Broadcast started" >> /opt/BotWave/broadcast.log
```

#### Example 3: Welcome Message for New Remote Shell Connections

**File**: `s_onwsjoin.hdl`
```plaintext
# Show connected clients when a new remote shell client joins
list
< echo "Welcome to BotWave! Type 'help' for commands."
```

#### Example 4: Automatic Playlist on Local Client

**File**: `l_onready.hdl`
```plaintext
# Start playing a playlist when local client is ready
queue +morning.wav,news.wav,music.wav
queue !
```

#### Example 5: Auto-start a live broadcast when a client connects

**File**: `s_onconnect.hdl`
```plaintext
# Start a live broadcast on the connecting client at 90 MHz
live {BW_CLIENT_ID} 90.0 "LIVE" "BotWave Radio"
< echo "Auto-started live for {BW_CLIENT_HOSTNAME} at $(date)"
```

#### Example 6: Client whitelist on connect

**File**: `/opt/BotWave/scripts/whitelist.sh` (or any other location)
```sh
#!/bin/sh

WHITELIST="pi pi1 radpi" # Each hostname is separated by a space
HOSTNAME="$BW_CLIENT_HOSTNAME"
FOUND=0

for h in $WHITELIST
do
    if [ "$h" = "$HOSTNAME" ]; then
        FOUND=1
        break
    fi
done

if [ "$FOUND" -ne 1 ]; then
    echo "< echo \"${HOSTNAME} is not on the whitelist. Kicking...\""
    echo "kick ${HOSTNAME} \"Not on whitelist\""
fi
```

**File**: `s_onconnect.hdl`
```plaintext
| sh /opt/BotWave/scripts/whitelist.sh # or any other path
```

### Troubleshooting Handlers

If your handlers aren't working:

1. **Check the file name** - Make sure it starts with the correct prefix (`s_` or `l_`)
2. **Verify file extension** - Use `.hdl` or `.shdl`
3. **Test commands manually** - Try running each command in the BotWave prompt
4. **Look at logs** - Use `.hdl` instead of `.shdl` temporarily to see execution logs

---

## System Startup Automation

BotWave can automatically start when your system boots using systemd services. This is perfect for dedicated broadcasting servers or clients that should always be running.

### Understanding AutoRun

The `bw-autorun` command creates and manages systemd services that:
- Start BotWave automatically on system boot
- Restart BotWave if it crashes
- Run in the background without user interaction
- Log output to the system journal

### Installing AutoRun

The basic command structure is:

```bash
sudo bw-autorun <mode> [arguments]
```

Where `<mode>` is one of:
- `client` - Install autorun for BotWave client
- `server` - Install autorun for BotWave server
- `local` - Install autorun for BotWave local client
- `all` - Install autorun for both client and server

Any arguments after the mode are passed directly to the BotWave program (e.g, if you pass `--talk`, it'll enable piwave debug logs).  
Please note that after the command exited, the service will directly be running, no reboot required.

### AutoRun Examples

#### Example 1: Server with Authentication

```bash
sudo bw-autorun server --pk MySecurePass123 --start-asap
```

This creates a service that:
- Starts `bw-server` on boot
- Uses passkey authentication
- Starts broadcasts immediately without waiting

#### Example 2: Client Connecting to Remote Server

```bash
sudo bw-autorun client 192.168.1.10 --pk MySecurePass123
```

This creates a service that:
- Starts `bw-client` on boot
- Connects to `192.168.1.10`
- Authenticates with the passkey

#### Example 3: Local Client for Standalone Broadcasting

```bash
sudo bw-autorun local --ws 8080 --pk LocalPass
```

This creates a service that:
- Starts `bw-local` on boot
- Enables WebSocket remote shell on port 8080
- Requires passkey for remote shell access

#### Example 4: Complete Server and Client Setup

```bash
# On your server machine
sudo bw-autorun server --pk BotWave2026 #don't actually use that pk ;')

# On your Raspberry Pi client
sudo bw-autorun client 192.168.1.100 --pk BotWave2026 
```

### Managing AutoRun Services

Once installed, you can manage services using standard systemd commands:

#### Viewing Service Status

```bash
# Check if service is running
sudo systemctl status bw-client
sudo systemctl status bw-server
sudo systemctl status bw-local
```

#### Starting/Stopping Services

```bash
# Start service manually
sudo systemctl start bw-client

# Stop service
sudo systemctl stop bw-client

# Restart service
sudo systemctl restart bw-client
```

#### Viewing Logs

```bash
# View recent logs
sudo journalctl -u bw-client -n 50

# Follow logs in real-time
sudo journalctl -u bw-client -f

# View logs from today
sudo journalctl -u bw-client --since today
```

### Using bw-autorun Management Commands

`bw-autorun` also provides convenient management commands:

```bash
# Start a service
sudo bw-autorun --start client

# Stop a service
sudo bw-autorun --stop server

# Restart a service
sudo bw-autorun --restart local

# View status and recent logs
sudo bw-autorun --status client

# Uninstall autorun service
sudo bw-autorun --uninstall client
```

> [!TIP]
> The `--status` command is especially useful as it shows both the service status and recent log entries in one command!
> 
---

## Complete Automation Example

Here's a complete example combining handlers and autorun for a clean setup:

### Scenario: Automated Music Broadcast Station

**Goal**: Run a 24/7 music station that automatically:
- Starts on boot
- Syncs music from a central library
- Rotates through a playlist
- Logs all broadcasts
- Restarts if anything fails

### Step 1: Set Up the Server

On your server machine:

```bash
# Install autorun
sudo bw-autorun server --pk TheBestStation
```

Create `s_onready_1_sync.shdl`:
```bash
sudo bw-nandl s_onready_1_sync.shdl
```

Add these commands:
```plaintext
# Showing the server IP is always great
< echo "My IP is: $(hostname -I)"

# Wait for all clients to connect
< sleep 20

# Sync music library to all clients
sync all /home/radio/music/
```


Create `s_onready_2_start.shdl`:
```bash
sudo bw-nandl s_onready_2_start.shdl
```

Add these commands:
```plaintext
< echo "Starting broadcast at $(date)"

# Setup the playlist to play every file at 90mhz, looping.
queue +*!
queue !all,90,true
```

### Step 2: Set Up the Client

On your Raspberry Pi:

```bash
# Install autorun
sudo bw-autorun client 192.168.1.10 --pk TheBestStation
```

### Step 3: Verify Everything Works

```bash
# Check server status
sudo systemctl status bw-server

# Check client status  
sudo systemctl status bw-client

# View server logs
sudo journalctl -u bw-server -f
```

Your automated radio station is now running! It will:
- Start automatically on boot
- Connect clients to the server
- Sync music files automatically
- Run 24/7 with automatic restarts

---

## Advanced Tips

### Using WebSocket Remote Control with AutoRun

You can enable remote shell control when using autorun:

```bash
# Server with WebSocket shell
sudo bw-autorun server --pk MyPass --ws 9939

# Local client with WebSocket control
sudo bw-autorun local --ws 9939 --pk LocalPass
```

Then connect remotely and send commands to control BotWave without SSH access.  
You can use a tool like [BWSC](https://github.com/douxxtech/bwsc) to connect to a remote BotWave shell

### Combining Multiple Handlers

You can create multiple handler files with the same prefix, they'll all execute:

```plaintext
s_onready_1_sync.hdl     # Syncs files
s_onready_2_notify.hdl   # Sends notifications
s_onready_3_cleanup.hdl  # Cleans old files
```

All three will run when the server is ready.

### Handler Execution Order

Handlers are executed in alphabetical order. Use this to control the sequence:

```plaintext
s_onready_01_first.hdl
s_onready_02_second.hdl
s_onready_03_third.hdl
```

> [!TIP]
> Start small with simple handlers and basic autorun setups. As you become comfortable, gradually add more automation to build your perfect broadcasting workflow!


> [!NOTE]
> If you want a real-world usage, you might want to check our cloud install system !  
> Try it with [Google Shell](https://shell.cloud.google.com/cloudshell/open?cloudshell_git_repo=https://github.com/dpipstudio/botwave&cloudshell_tutorial=misc_doc/google-shell.md&show=terminal) or [GitHub Codespaces](https://codespaces.new/dpipstudio/botwave).  
> If you just want to see the script that we use to setup BotWave and a tunnel handler, check [cloud-install.sh](https://github.com/dpipstudio/botwave/blob/main/misc_doc/cloud-install.sh).