# Launching mod/engine issues
When trying to launch a mod or engine in Flatpak (usually from just native Linux builds), it never launches. The simple fix is by making a `start.sh` file that that app runs with `flatpak-host`.

## Fixing it
Go to the instance where you want to launch the mod/engine. In that folder, create a bash script called `start.sh`, or run this command; `touch start.sh`.

Open the file, and write the command you wrote inside the `Execute Command` field to the `start.sh` script.

Inside of Solar Launcher, replace `Execute Command` with `bash start.sh`. Confirm, and then try launching it. It should succeed.

# Deeplinking/GameBanana not opening
Very common issue for flatpak, apperantly. Just run this command in your terminal.

```bash
curl -fsSL https://raw.githubusercontent.com/Team-SolarEngine/solar-lanucher/refs/heads/main/scripts/fix_flatpak_deeplink.sh | bash
```

If you don't trust this, then read the code first. If you don't understand the code, ask someone.