# QuillShift for Windows

QuillShift is a Markdown and plain-text editor for writing, organizing, and reusing AI prompts. It includes code highlighting, spell check, prompt templates, AGENTS.md templates, reusable snippets, and project history.

## [Download the latest Windows release](https://github.com/TheLegendHimself-Glitch/QuillShift-Downloads/releases/latest)

1. Under **Assets**, download the file ending in **Setup-x64.exe**. The ZIP and tar.gz archives contain this README.
2. Close QuillShift, then run the installer. The beta is unsigned. You can compare the file’s SHA-256 checksum with the value on the release page before installing.
3. Launch **QuillShift Beta** from the Windows Start menu.

Windows 10 or 11 x64 and .NET Framework 4.8 or later are required. Setup includes the WebView2 bootstrapper, which needs internet access if the runtime is missing. Codex integration is optional and requires a local Codex installation and sign-in.

## Updates

Starting with beta.34, QuillShift checks this public repository at startup. **No GitHub account or token is required.** Open **Help → Check for updates** to review release notes, download an update, and choose when to install. You can disable startup checks under **Settings → General → Updates**.

If you have beta.33 or earlier, run the latest installer once to switch to public updates. Your local settings, templates, and project history stay on your PC. If you created a personal access token solely for the earlier updater, you can revoke it in your GitHub settings.

## Moving to another PC

Install QuillShift on the new machine. Use **Studio → Backup, sync & migration** on the original PC to transfer selected settings, templates, and histories. Keep backups private. They can contain unencrypted prompts. Copy your own documents separately.
