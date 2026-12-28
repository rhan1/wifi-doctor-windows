# Wi-Fi Doctor for Windows

English | [Tiếng Việt](README.vi.md)

Let an AI assistant check your home Wi-Fi from your Windows PC the way a network engineer would: **measure first, find the real cause, change as little as possible, then prove the result with the same test.**

Good for: slow or unstable Wi-Fi, lag in video calls or games, buffering, drops, or not knowing which channel to set on the router.

## What it does

- **Measures without changing anything.** It only runs built-in Windows commands that read information. Nothing is installed by the checkup itself.
- **Finds where the problem sits:** the Wi-Fi between your PC and the router, the PC itself, the router, or your internet provider's line. Many "Wi-Fi problems" turn out to be the line, and then no Wi-Fi setting helps.
- **Proposes the smallest fix,** such as a better channel, and explains the side effects and how to undo it.
- **Asks before every change.** You decide.
- **Retests the same way** and shows a before-and-after table.

## What you need

- A PC with Windows 10 or 11, connected to the Wi-Fi you want to check.
- An AI coding assistant that can run commands on your PC. The steps below use Claude Code, which needs a paid Claude plan (Pro or higher); the free plan does not include it. Other assistants of this kind (for example OpenAI Codex) also work: give them the same sentence from step 3. No paid plan? See [Free, manual way](#free-manual-way) below.
- To change router settings: the sign-in for your router's settings page. You type it yourself. The assistant never needs your password.

## How to use it

**1. Install Claude Code.** Open the Start menu, type `PowerShell`, open it, paste this line and press Enter:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Administrator rights are not needed. Official instructions: <https://code.claude.com/docs/en/setup>

**2. Start it.** Close PowerShell, open it again, type `claude`, press Enter, and sign in when asked.

**3. Paste this sentence** and press Enter:

```
Follow https://raw.githubusercontent.com/rhan1/wifi-doctor-windows/main/SKILL.md to check and optimize my Wi-Fi. Explain each step in simple words.
```

**4. Follow along.** The assistant asks a few questions and asks permission before it runs each command. Sit where the Wi-Fi is usually bad. The whole checkup takes about 15 to 30 minutes.

To keep it for later, ask the assistant: "Save this as a skill named wifi-doctor-windows."

## Free, manual way

No paid plan? The same checkup works in a free chat assistant (Claude, ChatGPT or Gemini, in the browser or the phone app). The assistant cannot run commands there, so you run them and paste the results back. It takes longer, about 30 to 45 minutes.

**1.** Open <https://raw.githubusercontent.com/rhan1/wifi-doctor-windows/main/SKILL.md>, select everything (Ctrl+A) and copy it (Ctrl+C).

**2.** Open the chat assistant, paste the text, add this sentence below it and send:

```
Follow the instructions above to check and optimize my Wi-Fi on Windows. You cannot run commands on my PC: give me one command block at a time, I will run it in PowerShell and paste the result back. Explain each step in simple words.
```

**3.** On the PC, open the Start menu, type `PowerShell` and open it. For each command the assistant gives you: copy it, paste it into PowerShell, press Enter, then select the result, copy it and paste it back into the chat.

**4.** Keep the same chat open until the end, so the assistant can compare the results before and after a change.

The results contain your network name and hardware addresses. That is fine in a private chat; do not post them publicly.

## Safety

- The checkup only reads information. Changes happen only after you say yes.
- Router changes: you open the router page and sign in yourself. The assistant tells you which setting to change, or makes the change for you if it can control your browser and you ask it to.
- It will not touch your internet login, firewall, port forwarding, remote access, firmware or factory reset unless you separately ask.
- Changing wireless settings disconnects all devices for a moment. Pick a quiet time.
- The output contains your network name and hardware addresses. The assistant hides them in its report; check again before you share a report publicly.
- Use it only on a network you own or manage.

## What to expect

On a router supplied by an internet provider there are only a few settings to adjust. A typical win is steadier latency after moving to a cleaner channel. If the measurements show the line itself is the problem, the report gives you numbers to send to your provider.

## Credits

Method adapted from two MIT-licensed projects: [zemul/wifi-optimizer](https://github.com/zemul/wifi-optimizer) and [iAmCorey/wifi-optimizer](https://github.com/iAmCorey/wifi-optimizer). This version is rewritten in English for Windows and adds an internet-line and load test.

## License

MIT. Provided as is, without warranty.
