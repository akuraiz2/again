# Again

A small Windows app that repeats clicks, keys and recorded steps for you.

**[Download Again 4.1](https://github.com/akuraiz2/again/raw/main/Again.zip)** (Windows 10 and 11)

![Press keys for you](pictures/press.png)

## What it does

- **Click:** any speed, any button, on any spot
- **Press:** any key or shortcut, or type text
- **Combine:** mouse and keys at the same time, each with its own speed
- **Record:** do a task once, then play it again
- **Adjust:** theme, start key, small bar and countdown

![Run mouse and keys together](pictures/combine.png)

## Start

1. Download the zip and open it.
2. Move `Again.exe` anywhere you like, then open it.
3. Press **F6** to start. Press **Esc** to stop everything.

### Or install with cmd

Open **Command Prompt**, paste this line and press Enter:

```bat
curl -fL -o "%TEMP%\Again.zip" https://github.com/akuraiz2/again/raw/main/Again.zip && tar -xf "%TEMP%\Again.zip" -C "%LOCALAPPDATA%" && start "" "%LOCALAPPDATA%\Again\Again.exe"
```

It downloads Again, puts it in `%LOCALAPPDATA%\Again` and opens it. To update, close Again and run the same line. To remove it, close Again and run `rmdir /s /q "%LOCALAPPDATA%\Again"`.

Windows may show a blue warning, because the app is new and not signed.

## New in 4.1

- Calmer panel, with less on screen
- Warns you when two actions would run at the same moment
- Asks before it deletes a recording
- Two mouse lines on different spots no longer mix up

## Good to know

- Everything stays on your PC, in `Documents\Again`. The app never goes online.
- Recordings are plain text files. Do not record passwords.
- It cannot control apps that run as administrator.
- Some games do not allow tools like this. Check their rules first.

[Privacy](PRIVACY.md)
