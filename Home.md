<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Jarvis Wiki</span></h1><p><span>Welcome to the official wiki for </span><strong><span>Jarvis</span></strong><span>, a personal AI voice assistant built with Python, Ollama, and Edge TTS.</span></p><p><span>Jarvis runs locally using an Ollama language model, streams responses in real time, speaks answers aloud, and stores conversations as individual JSON files for persistent history.</span></p><h2><span>Features</span></h2><ul><li><p><strong><span>Local AI:</span></strong><span> Generate responses using locally running Ollama models.</span></p></li><li><p><strong><span>Real-Time Responses:</span></strong><span> Display model output as it arrives.</span></p></li><li><p><strong><span>Voice Interaction:</span></strong><span> Convert responses to speech using Edge TTS, with fallback options for Windows speech and audio playback.</span></p></li><li><p><strong><span>Persistent Memory:</span></strong><span> Save conversation records with timestamps, model information, response duration, and speech status.</span></p></li><li><p><strong><span>Personalization:</span></strong><span> Remember your name and configure the model, voice, and speech speed.</span></p></li><li><p><strong><span>System Diagnostics:</span></strong><span> Check internet connectivity, Ollama availability, memory storage, CPU, RAM, disk space, and available temperature readings.</span></p></li><li><p><strong><span>Cross-Platform Support:</span></strong><span> Run on Windows and WSL using installation scripts.</span></p></li><li><p><strong><span>Graceful Fallbacks:</span></strong><span> Continue text-based interaction when speech playback or memory storage is unavailable.</span></p></li></ul><h2><span>Requirements</span></h2><ul><li><p><span>Python 3.10 or newer</span></p></li><li><p><span>Ollama installed in Windows or WSL</span></p></li><li><p><span>At least one Ollama model downloaded</span></p></li><li><p><span>Internet access for Edge TTS and online connectivity checks</span></p></li></ul><h2><span>Installation</span></h2><h3><span>1. Install an Ollama model</span></h3><p><span>Install </span><a href="https://ollama.com/"><span>Ollama</span></a><span> and download a model:</span></p><pre><code><span>ollama pull llama3.2</span></code></pre><h3><span>2. Install Jarvis</span></h3><p><strong><span>Windows PowerShell:</span></strong></p><pre><code><span>powershell -ExecutionPolicy Bypass -File .\install-windows.ps1</span></code></pre><p><span>Open a new terminal after installation.</span></p><p><strong><span>WSL:</span></strong></p><pre><code><span>bash install-wsl.sh</span></code></pre><p><span>Open a new shell or reload your profile:</span></p><pre><code><span>source ~/.profile</span></code></pre><h3><span>3. Start Jarvis</span></h3><p><span>Run the following command in your terminal:</span></p><pre><code><span>jarvis</span></code></pre><p><span>Jarvis will perform startup checks and ask for your name when necessary.</span></p><h2><span>Commands</span></h2>
Command | Description
-- | --
jarvis | Start the assistant
/settings | Configure the Ollama model, voice, and speech speed
exit | Close the assistant
quit | Close the assistant
q | Close the assistant

<p><span>By default, Jarvis checks </span><code><span>http://localhost:11434</span></code><span> and then attempts to discover Ollama through the WSL network.</span></p><p><span>If Ollama is accessible only through WSL's loopback interface, additional network configuration may be required.</span></p><h2><span>How Speech Works</span></h2><p><span>Jarvis streams text from Ollama and begins preparing speech after the first seven words. Upcoming phrases are synthesized while a separate playback worker plays them in sequence, allowing text generation and audio playback to proceed concurrently.</span></p><p><span>If Edge TTS or the preferred playback method is unavailable, Jarvis attempts supported fallback options. Text responses remain available even if speech fails.</span></p><h2><span>Conversation Memory</span></h2><p><span>Jarvis stores each exchange as a separate JSON file inside the </span><code><span>memory/</span></code><span> directory.</span></p><p><span>Records can include:</span></p><ul><li><p><span>Timestamp</span></p></li><li><p><span>Model used</span></p></li><li><p><span>Response duration</span></p></li><li><p><span>Speech status</span></p></li><li><p><span>Successful responses and failed attempts</span></p></li></ul><p><span>Your name is stored separately in </span><code><span>memory/profile.json</span></code><span>.</span></p><p><span>Keep the memory directory private because it may contain personal information and conversation history. Avoid committing personal memory files, credentials, or sensitive logs to a public repository.</span></p><h2><span>Troubleshooting</span></h2><p><strong><span>Jarvis cannot connect to Ollama</span></strong></p><ul><li><p><span>Confirm that Ollama is running.</span></p></li><li><p><span>Verify the selected model is installed.</span></p></li><li><p><span>Check </span><code><span>OLLAMA_URL</span></code><span> and </span><code><span>OLLAMA_MODEL</span></code><span>.</span></p></li><li><p><span>If using WSL, verify that the Ollama server is reachable from the environment running Jarvis.</span></p></li></ul><p><strong><span>Speech is not working</span></strong></p><ul><li><p><span>Check your internet connection for Edge TTS.</span></p></li><li><p><span>Verify that the required audio libraries and playback tools are available.</span></p></li><li><p><span>On Windows, check installed SAPI voices and the default audio output.</span></p></li></ul><p><strong><span>The </span></strong><code><strong><span>jarvis</span></strong></code><strong><span> command is not recognized</span></strong></p><ul><li><p><span>Re-run the appropriate installation script.</span></p></li><li><p><span>Open a new terminal or reload your shell profile.</span></p></li><li><p><span>Verify that the installation directory is included in your shell's command path.</span></p></li></ul><p><strong><span>Memory is unavailable</span></strong></p><ul><li><p><span>Check write permissions for the </span><code><span>memory/</span></code><span> directory.</span></p></li><li><p><span>Ensure the disk has sufficient free space.</span></p></li><li><p><span>Remember that Jarvis can continue text interaction when memory storage is unavailable.</span></p></li></ul><h2><span>Uninstallation</span></h2><p><span>Use the uninstall menu provided by the installer and confirm the removal when prompted.</span></p><p><span>The uninstaller removes the registered command, private Python environment, and preferences. Project files and conversation history remain, so remove them separately if you no longer need them.</span></p><h2><span>Security</span></h2><p><span>Please report vulnerabilities responsibly. See the repository's </span><code><span>SECURITY.md</span></code><span> file for supported versions and reporting instructions.</span></p><p><span>Do not expose sensitive conversation history, credentials, or private configuration files in public issues.</span></p><h2><span>Contributing</span></h2><p><span>Contributions, bug reports, and feature suggestions are welcome. Before submitting a pull request:</span></p><ol start="1"><li><p><span>Explain the problem or improvement.</span></p></li><li><p><span>Test the changes in the relevant environment.</span></p></li><li><p><span>Update the documentation when behavior changes.</span></p></li><li><p><span>Avoid including personal data or secrets.</span></p></li></ol><h2><span>Project Status</span></h2><p><strong><span>Current release:</span></strong><span> v1</span></p><p><span>Jarvis is an evolving personal AI assistant. Features, installation instructions, and supported configurations may change in future releases.</span></p><div><hr></div><p><em><span>Built with Python, Ollama, and Edge TTS — a personal assistant designed around local AI, voice, and persistent memory.</span></em></p></body></html><!--EndFragment-->
</body>
</html># Jarvis Wiki

Welcome to the official wiki for **Jarvis**, a personal AI voice assistant built with Python, Ollama, and Edge TTS.

Jarvis runs locally using an Ollama language model, streams responses in real time, speaks answers aloud, and stores conversations as individual JSON files for persistent history.

## Features

- **Local AI:** Generate responses using locally running Ollama models.
- **Real-Time Responses:** Display model output as it arrives.
- **Voice Interaction:** Convert responses to speech using Edge TTS, with fallback options for Windows speech and audio playback.
- **Persistent Memory:** Save conversation records with timestamps, model information, response duration, and speech status.
- **Personalization:** Remember your name and configure the model, voice, and speech speed.
- **System Diagnostics:** Check internet connectivity, Ollama availability, memory storage, CPU, RAM, disk space, and available temperature readings.
- **Cross-Platform Support:** Run on Windows and WSL using installation scripts.
- **Graceful Fallbacks:** Continue text-based interaction when speech playback or memory storage is unavailable.

## Requirements

- Python 3.10 or newer
- Ollama installed in Windows or WSL
- At least one Ollama model downloaded
- Internet access for Edge TTS and online connectivity checks

## Installation

### 1. Install an [Ollama](https://ollama.com/) model

Install [Ollama](https://ollama.com/) and download a model:

```bash
ollama pull llama3.2
```

### 2. Install Jarvis

**Windows PowerShell:**

```powershell
powershell -ExecutionPolicy Bypass -File .\install-windows.ps1
```

Open a new terminal after installation.

**WSL:**

```bash
bash install-wsl.sh
```

Open a new shell or reload your profile:

```bash
source ~/.profile
```

### 3. Start Jarvis

Run the following command in your terminal:

```bash
jarvis
```

Jarvis will perform startup checks and ask for your name when necessary.

## Commands

| Command | Description |
| --- | --- |
| `jarvis` | Start the assistant |
| `/settings` | Configure the Ollama model, voice, and speech speed |
| `exit` | Close the assistant |
| `quit` | Close the assistant |
| `q` | Close the assistant |

## Configuration

Jarvis supports environment variables for Ollama configuration.

| Variable | Purpose |
| --- | --- |
| `OLLAMA_URL` | Set the preferred Ollama server URL |
| `OLLAMA_MODEL` | Override the selected Ollama model |

By default, Jarvis checks `http://localhost:11434` and then attempts to discover Ollama through the WSL network.

If Ollama is accessible only through WSL's loopback interface, additional network configuration may be required.

## How Speech Works

Jarvis streams text from Ollama and begins preparing speech after the first seven words. Upcoming phrases are synthesized while a separate playback worker plays them in sequence, allowing text generation and audio playback to proceed concurrently.

If Edge TTS or the preferred playback method is unavailable, Jarvis attempts supported fallback options. Text responses remain available even if speech fails.

## Conversation Memory

Jarvis stores each exchange as a separate JSON file inside the `memory/` directory.

Records can include:

- Timestamp
- Model used
- Response duration
- Speech status
- Successful responses and failed attempts

Your name is stored separately in `memory/profile.json`.

Keep the memory directory private because it may contain personal information and conversation history. Avoid committing personal memory files, credentials, or sensitive logs to a public repository.

## Troubleshooting

**Jarvis cannot connect to Ollama**

- Confirm that Ollama is running.
- Verify the selected model is installed.
- Check `OLLAMA_URL` and `OLLAMA_MODEL`.
- If using WSL, verify that the Ollama server is reachable from the environment running Jarvis.

**Speech is not working**

- Check your internet connection for Edge TTS.
- Verify that the required audio libraries and playback tools are available.
- On Windows, check installed SAPI voices and the default audio output.

**The `jarvis` command is not recognized**

- Re-run the appropriate installation script.
- Open a new terminal or reload your shell profile.
- Verify that the installation directory is included in your shell's command path.

**Memory is unavailable**

- Check write permissions for the `memory/` directory.
- Ensure the disk has sufficient free space.
- Remember that Jarvis can continue text interaction when memory storage is unavailable.

## Uninstallation

Use the uninstall menu provided by the installer and confirm the removal when prompted.

The uninstaller removes the registered command, private Python environment, and preferences. Project files and conversation history remain, so remove them separately if you no longer need them.

## Security

Please report vulnerabilities responsibly. See the repository's `SECURITY.md` file for supported versions and reporting instructions.

Do not expose sensitive conversation history, credentials, or private configuration files in public issues.

## Contributing

Contributions, bug reports, and feature suggestions are welcome. Before submitting a pull request:

1. Explain the problem or improvement.
2. Test the changes in the relevant environment.
3. Update the documentation when behavior changes.
4. Avoid including personal data or secrets.

## Project Status

**Current release:** v1

Jarvis is an evolving personal AI assistant. Features, installation instructions, and supported configurations may change in future releases.

---

*Built with Python, Ollama, and Edge TTS — a personal assistant designed around local AI, voice, and persistent memory.*