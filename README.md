# Again

A small Windows app that repeats clicks, keys and recorded steps for you. Free. No account needed. It never goes online.

![Let it click for you](pictures/1-let-it-click.png)

## Get it

- **[Microsoft Store](https://apps.microsoft.com/detail/9NL3SNKN6H57)**: updates by itself
- **[Download Again 4.2](https://github.com/akuraiz2/again/raw/main/Again.zip)**: open the zip, move `Again.exe` anywhere you like, then open it

Windows 10 and 11. Windows may show a blue warning for the download, because the app is new and not signed.

### Or install with cmd

Open **Command Prompt**, paste this line and press Enter:

```bat
curl -fL -o "%TEMP%\Again.zip" https://github.com/akuraiz2/again/raw/main/Again.zip && tar -xf "%TEMP%\Again.zip" -C "%LOCALAPPDATA%" && start "" "%LOCALAPPDATA%\Again\Again.exe"
```

It downloads Again, puts it in `%LOCALAPPDATA%\Again` and opens it. To update, close Again and run the same line. To remove it, close Again and run `rmdir /s /q "%LOCALAPPDATA%\Again"`.

## New here?

The first time you open Again, a short tour starts. It clicks a circle by itself, so you can see it work. You can open the tour again under **Learn**.

![New here? Learn in 30 seconds](pictures/6-learn.png)

## What it does

- **Click:** any speed, any button, the wheel, on any spot
- **Press:** any key or shortcut, or type text
- **Combine:** mouse and keys at the same time, each with its own speed
- **Record:** do a task once, then play it again
- **Switch:** keep setups and bring one back with one click

![Click or press at any speed](pictures/2-any-speed.png)
![Run mouse and keys together](pictures/3-together.png)
![Do it once, play it again](pictures/4-record.png)
![Switch setups in one click](pictures/5-switch.png)

## Keys to remember

| Key | What it does |
|---|---|
| **F6** | Start, or stop |
| **Esc** or **F7** | Stop what runs |
| **F8** | Record, then finish |

## New in 4.2

- A first tour, and a Learn page with easy steps
- A new look with clearer words
- Setups you can switch with one click
- Side buttons and the wheel in Click
- Share a recording as a file
- Asks before your first recording
- Tells you when an app does not let it click
- Lighter while it runs

## Good to know

- Everything stays on your PC, in `Documents\Again`.
- Typed words and recordings are protected by your Windows account. They will not open on another PC, in older versions, or after Windows is installed again. Use **Save copy** to share or keep one; anyone can read that copy.
- Do not record passwords.
- To remove everything, use **Delete all data** in Adjust.
- It cannot control apps that run as administrator. It tells you when that happens.
- Use it only where automation is allowed. Some games do not allow it.

[Privacy](PRIVACY.md)
