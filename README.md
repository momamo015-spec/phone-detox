# phone-detox
Make an old Android phone fast again with Claude Code or Codex or antegravety: a tiny ad-free home screen plus the prompt and skills to clean it up

https://youtu.be/nVfX2fn2rpE?si=8p0DRh116H7a7c7w

  
Get started
1. Turn on developer mode on the phone. Settings → Device Preferences → About → press Build 7 times. Then turn on USB debugging in Developer options. Stuck? Read the notes and warnings first.

2. Open Claude Code or Codex or antegravety on your laptop. The laptop and TV must be on the same Wi-Fi.

3. Paste this in.

Help me clean up my Android phone and make it faster.
My phone is a <brand and model>, running Android <version>.

1. Before changing anything, explain clearly:
   this may disable system apps and permissions, which carries risk.
   The phone could lose important features, become unstable, or fail to boot.
   You are an AI and can make mistakes. We must keep an undo list.
   Ask me to confirm before continuing.

2. Connect to my phone through ADB over Wi-Fi.
   Walk me through enabling Developer options and Wireless debugging.
   Never continue if the phone is not connected and identified correctly.

3. Before changing anything, list every installed app in plain English:
   - safe to disable
   - required by Android or the manufacturer
   - apps I use
   - unknown or needing review
   Also show free storage, RAM, battery level, Android version, and model.

4. Ask me before every change.
   Disable apps instead of uninstalling them.
   Never delete personal data.
   Keep a detailed undo list with the exact command for every change.

5. Never disable or modify:
   Google Play services,
   Google Play Store,
   Settings,
   System UI,
   the current launcher,
   Package Installer,
   Permission Controller,
   the default keyboard,
   Bluetooth,
   Wi-Fi,
   mobile network and telephony services,
   emergency calling,
   contacts and SMS providers,
   biometrics and lock-screen services,
   Android System,
   backup and restore services,
   device policy or security services,
   accessibility services I use,
   or anything required for the phone to boot.
   If you are unsure, leave it enabled.

6. Remove or disable only confirmed bloatware, advertisements,
   promotional apps, duplicate apps, unused manufacturer services,
   analytics, demos, and unwanted recommendation services.
   Do not disable an app only because its name is unclear.

7. Install the Lumo OS phone launcher from the local project.
   It must provide:
   - a clean glass-style home screen
   - a tile that opens the second Lumo workspace
   - normal phone app launching
   - no TV-only features such as HDMI or TV remote controls
   - no advertisements
   - an easy way to return to the original launcher

8. Keep Android animations reasonable, but do not disable them blindly.
   Ask before changing animation scales.
   Set screen timeout to 5 minutes only after asking me.
   Do not change lock-screen, battery, notification, emergency, or security settings
   without my explicit approval.

9. Before finishing:
   wait 30 seconds after the last change,
   restart the phone once,
   confirm it boots normally,
   verify calls, mobile data, Wi-Fi, Bluetooth, keyboard,
   Play Store, notifications, camera, fingerprint/face unlock,
   and the original launcher.
   Show free storage and RAM before and after.

10. At the end:
    show every change made,
    show how to undo each change,
    confirm that personal data was not deleted,
    and remind me to turn off Wireless debugging and USB debugging.
    Leave debugging enabled only while we are actively testing or undoing changes.
