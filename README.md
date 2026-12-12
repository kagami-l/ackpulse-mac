# AckPulse

[简体中文](README.zh-CN.md)

AckPulse brings notifications and permission approvals from Claude Code, Codex and OpenCode on your Mac to iPhone and Apple Watch. From iPhone or Apple Watch you can also send follow-up instructions after the agent replies, and answer questions from Claude Code and OpenCode and Claude Code's plans.

This repository publishes the Mac app's releases. Downloads, help and the recommended version are on [ackpulse.cc](https://ackpulse.cc/).

## Requirements and download

- macOS 14 or later; the Mac app supports Apple silicon and Intel Macs.
- iOS 17 or later. Apple Watch is optional and requires watchOS 10 or later.
- Claude Code or Codex installed and run at least once on the Mac, or OpenCode 2. OpenCode 1 is not supported.
- A trusted local network reachable by both Mac and iPhone.

Download the signed and notarized Mac app from [ackpulse.cc](https://ackpulse.cc/). [Releases](../../releases) carry the same DMG files with their SHA-256 checksums. The iPhone app, with its optional Apple Watch app, is distributed through the App Store; see the website for availability.

AckPulse 1.x on Mac, iPhone and Apple Watch can be mixed, with newer features limited by the older app; sending messages needs 1.1 or later on both iPhone and Mac, and answering questions and plans, end-to-end encryption and pasting pairing info need 1.2 or later on both. OpenCode needs AckPulse for Mac 1.3 or later; iPhone and Apple Watch on 1.2 also work with it, but show it as `opencode`. The **To answer** card on Apple Watch needs 1.4 or later on both iPhone and Mac, and questions with more than four options need AckPulse for Mac 1.4 or later. Mac and iPhone version numbers do not need to match; keep each app up to date. The 0.1.x beta builds are not compatible with 1.x; update every device to 1.x.

## Install and connect

1. Open the DMG, drag **AckPulse** into **Applications** and eject the disk image. Open AckPulse from Applications; do not run it from inside the DMG.
2. On Mac, open **Devices → Add iPhone** and choose **Generate Pairing Code**.
3. On iPhone, tap **Scan QR Code** and scan the code shown on Mac. If you cannot scan, click **Copy Pairing Info** on Mac, then on iPhone tap **Paste Pairing Info**, paste it and tap **Connect and Pair**; pasting needs AckPulse 1.2 or later on both. Allow Local Network access and Notifications; camera access is only needed for scanning.
4. On Mac, add your working folder under **Projects** and connect Claude Code or Codex under **Integrations**, keeping **Active sessions and messages** on and, for Claude Code, **Answer questions and confirm plans** ticked. For Codex, review and trust AckPulse's hooks in Codex when prompted, then check the integration status in AckPulse. For OpenCode, start OpenCode 2 on the Mac and turn on **Connect OpenCode**; AckPulse installs nothing in OpenCode.
5. Start a task in that folder. When the agent asks for permission, choose **Allow once** or **Deny** on iPhone or Apple Watch. Allowing may let the requested operation run on your Mac.
6. After the agent replies, open the reply on iPhone or Apple Watch and send it one message, for example to run the tests again. You can send one message per reply, for a limited time after it.
7. When Claude Code or OpenCode asks a question, or Claude Code presents a plan, answer on iPhone or Apple Watch: choose an option or write your own, tap **Approve plan**, or describe what to change and tap **Keep planning**. Questions and plans waiting for your answer are listed under **Needs attention** on iPhone and in the **To answer** card on the Apple Watch home screen.

Claude's terminal prompt remains answerable during remote approval, and so do its questions and plans; the first answer wins. Codex waits for a remote answer first, then returns to its configured approval flow if no answer arrives in time. Answer Codex questions and plans in the agent on your Mac. OpenCode's own prompts stay answerable on the Mac too, and the first answer wins. OpenCode sessions started with `--standalone` or connected to another server are not shown.

## Update

AckPulse 1.1.1 and later check for a new version once a day. When one is available, the menu bar panel and **Overview** show a notice. Open **Settings → Version and updates** and choose **Install Update**; AckPulse downloads, verifies and installs it, then reopens. You can also choose **Check for Updates…** there or in the AckPulse menu, or turn off **Check for updates automatically**. If approvals are pending, AckPulse waits until they are handled before it restarts.

AckPulse 1.1.0 and earlier cannot update themselves, so install 1.1.1 or later by hand once. Use the same steps if an in-app update keeps failing: finish pending approvals and choose **Quit AckPulse**; closing the window keeps the service running. Replace AckPulse in Applications with the app from the new DMG, eject the image and reopen AckPulse. Either way, pairing, projects, preferences and history are kept.

After updating, follow any prompts in **Integrations**: **Complete Approval Setup** for Claude, or **Complete Codex Setup** for Codex followed by trusting the updated hooks in Codex. If an agent still points to another copy of AckPulse, use **Review and Repair…** for Claude or **Repair Codex Connection** for Codex.

Updating from 1.3 to 1.4 needs no new setup. The **To answer** card on Apple Watch needs the Mac on 1.4 as well.

Updating from 1.2 to 1.3 needs no new setup: Claude Code and Codex keep working as before, and OpenCode is not connected until you turn on **Connect OpenCode**.

After updating the Mac from a version earlier than 1.2, also do two things under **Integrations**. If **Active sessions and messages** was on for Claude Code, turn it off and on again, and run `/reload-plugins` in Claude Code sessions that are already open; otherwise messages cannot be sent. Tick **Answer questions and confirm plans** again; otherwise you get no alerts when Claude Code asks a question or presents a plan. Once your iPhone is on 1.2 or later as well, generate a new pairing code on the Mac, then open **Settings → Mac** on iPhone and tap **Scan Again to Enable Encryption**: the pairing you already have is not encrypted until you do.

If AckPulse reports incompatible versions, update the app on the device it names. Re-pairing or clearing data does not fix a version mismatch.

## Troubleshooting

- **Cannot connect:** check that AckPulse is running on Mac, Local Network access is allowed on iPhone, and both devices are on the same trusted network. Guest Wi-Fi, device isolation, VPN routing and firewalls can block the connection. If it still cannot connect, for example after the Mac joined another network, generate a new pairing code on the Mac and pair again from **Settings → Mac** on iPhone.
- **Port in use:** if AckPulse on the Mac says its port is in use by another app, quit that app, which is often another copy of AckPulse, then reopen AckPulse. Until then, AckPulse receives no events from your agents and iPhone cannot connect. From 1.3, AckPulse no longer moves to another port when this happens.
- **No notifications:** allow Notifications, check Focus settings, then open AckPulse on iPhone and reconnect. Check the iPhone's push registration under **Devices** on Mac.
- **No approval:** check the project and integration settings. The agent must actually be asking for permission. For Codex, also check hook trust and the remote approval wait time. OpenCode asks for permission only where its own rules say so; with its default rules it allows almost everything, so few approvals or none is normal.
- **Cannot send a message:** messages go to the session's latest reply, one per reply and for a limited time after it. Both iPhone and Mac need AckPulse 1.1 or later, with **Active sessions and messages** on in **Integrations**. From AckPulse for Mac 1.2, messages to Claude Code need Claude Code 2.1.302 or later. If you see **This session can't take a message right now**, run `/reload-plugins` in that session; if the Mac was updated from an earlier version, also turn **Active sessions and messages** off and on again once.
- **Cannot answer a question or plan:** answering needs AckPulse 1.2 or later on both iPhone and Mac, with **Answer questions and confirm plans** ticked for Claude Code in **Integrations**; tick it again if the Mac was updated from a version earlier than 1.2. For OpenCode, the Mac needs 1.3 or later, with **Answer questions** ticked under OpenCode; questions with more than four options need the Mac on 1.4 or later. Some questions arrive as an alert only, without options; answer those on the Mac.
- **Switch Mac:** use **Settings → Mac** on iPhone to change Mac or remove pairing. **Forget Previous Mac and Continue** clears only the iPhone side; remove that iPhone under **Devices** on the old Mac when it is available.

With AckPulse 1.2 or later on both iPhone and Mac, a new pairing is end-to-end encrypted. A pairing made before the update is encrypted only after you scan again, and a pairing with an earlier version on either side is not encrypted, so pair and use AckPulse only on a trusted network. Encryption does not change where AckPulse works: details, approvals, messages and answers still need both devices on the same local network. Notifications depend on connectivity and system delivery. Approvals need a live request and a connection to the paired Mac; old notifications cannot approve an ended request.

## Support and privacy

See [AckPulse Support](https://ackpulse.cc/support/) or email [hi@ackpulse.cc](mailto:hi@ackpulse.cc). Report reproducible problems in [Issues](../../issues); issues are public, so remove credentials and private project or event details first.

Diagnostics stay on your devices unless you choose to copy and share them; review copied information before sharing. To check for updates, the Mac app requests update information from `downloads.ackpulse.cc` once a day and downloads an update only after you choose to install it; you can turn automatic checks off in Settings. Read the [Privacy Policy](https://ackpulse.cc/privacy/) (a [copy](PRIVACY.md) is kept here) and the [Terms](https://ackpulse.cc/terms/).
