# 🚀 Send with LocalSend – Nemo Extension

> Add a **"Send with LocalSend"** option to your file manager context menu to easily share files via [LocalSend](https://localsend.org) using its Flatpak version.

This script automatically:
- Detects your Linux distribution
- Installs **Nemo** and **nemo-python** if needed
- Creates a **context menu extension** for Nemo
- Enables one-click sharing of files via `org.localsend.localsend_app`

Perfect for users who miss Nautilus Python extensions — **Nemo brings back full extensibility!**

---

## 🖼️ Preview

Right-click any file in Nemo → **Send with LocalSend**

![Preview](screenshots/preview.png)

---

## ⚡ Quick Install (One-Liner)

Install everything with a single command:

```bash
curl -L <YOUR_RAW_GITHUB_LINK_HERE> | bash
```

> 🔁 Replace `<YOUR_RAW_GITHUB_LINK_HERE>` with the raw URL to your script on GitHub.

Example:
```bash
curl -L https://github.com/yourusername/yourrepo/raw/main/install-nemo-localsend.sh | bash
```

---

## 📦 Manual Installation

1. Download the script:
   ```bash
   wget https://github.com/yourusername/yourrepo/raw/main/install-nemo-localsend.sh
   ```

2. Make it executable:
   ```bash
   chmod +x install-nemo-localsend.sh
   ```

3. Run it:
   ```bash
   ./install-nemo-localsend.sh
   ```

---

## ✅ Requirements

- **Flatpak**: `org.localsend.localsend_app` must be installed
- **Nemo File Manager** (script installs it automatically)
- **nemo-python** (also installed automatically)

If not already installed, run:
```bash
flatpak install flathub org.localsend.localsend_app
```

---

## 🔧 What This Script Does

| Step | Action |
|------|--------|
| 1 | Detects your Linux distribution (Ubuntu, Fedora, Arch, etc.) |
| 2 | Installs `nemo` and `nemo-python` using your package manager |
| 3 | Creates a Python extension in `~/.local/share/nemo-python/extensions/` |
| 4 | Adds "Send with LocalSend" to the right-click context menu |
| 5 | Restarts Nemo to load the extension |

---

## 💡 Usage

After installation:
1. Open **Nemo** (search "Files" in your app menu)
2. Right-click any file
3. Click **"Send with LocalSend"**
4. Choose a device to send to 🎉

> ✅ Works with multiple selected files!

---

## 🐧 Supported Distributions

| Distro | Supported | Package Manager |
|-------|-----------|----------------|
| Ubuntu | ✅ | `apt` |
| Debian | ✅ | `apt` |
| Fedora | ✅ | `dnf` |
| CentOS / RHEL / Rocky | ✅ | `dnf` |
| openSUSE | ✅ | `zypper` |
| Arch Linux | ✅ | `pacman` |
| Manjaro | ✅ | `pacman` |
| Linux Mint | ✅ | `apt` |

---

## 🔧 Troubleshooting

### 🚫 "Send with LocalSend" doesn't appear?
- Make sure Nemo is running: `nemo -q && nemo &`
- Check the extension exists:  
  `~/.local/share/nemo-python/extensions/localsend-send.py`
- Run Nemo from terminal to see errors:  
  `nemo --debug`

### ❌ Flatpak app not launching?
Ensure LocalSend is installed:
```bash
flatpak list | grep localsend
```

If not:
```bash
flatpak install flathub org.localsend.localsend_app
```

### 🔄 Want to remove the extension?
```bash
rm -rf ~/.local/share/nemo-python
nemo -q
```

---

## 🛠️ Want Nemo as Default File Manager?

```bash
xdg-mime default nemo.desktop inode/directory
gio mime inode/directory nemo.desktop
```

Now folders open in Nemo by default.

---

## 📄 License

This project is licensed under the **MIT License**. See `LICENSE` for details.

> LocalSend is a third-party app. This script is **not affiliated** with the LocalSend team.

---

## 🙌 Feedback & Contributions

Found a bug? Want a new feature (like Thunar or Caja support)?  
Open an issue or PR — contributions welcome!

---

✨ **Share files faster. Right-click. Send. Done.**
