# Grizzly Note Taker

**Simple Offline Journaling Tools**  
Built by **Grizzly System Engineering** – East Helena, Montana  

[https://grizzlyse.com](https://grizzlyse.com) | (406) 439-8127 | info@grizzlyse.com  

Two versions of a clean, private, 100% local note-taking/journaling app — no cloud, no account, no tracking.  
Perfect for personal reflections, Bible study notes, business ideas, client recaps, or daily thoughts.

Both tools save notes as plain `.txt` files in the same folder as the script. They do not encrypt or password-protect those files; use fictional notes when evaluating them.

## Available Tools

### 1. note_taker.py – Console Edition  
Straightforward command-line tool for terminal users.

**Features**
- Create named journals (spaces become underscores in the filename)
- Add notes continuously (type lines, end with `done`)
- View full journal content with word count
- Append summaries (type/paste manually)
- Clear menu + colorful output (via colorama)
- Graceful exit with full file path

**Quick Start** (from the repository root)

```sh
python -m pip install colorama
cd "Python Apps/Note taker"
python note_taker.py
```

Enter a title, choose a menu option, type `done` when adding notes, and pick 4 to exit.

### 2. note_taker_gui.py – GUI Edition
Modern desktop window version for easier typing and reading.
Features

Direct typing in main text area (no pop-up for notes)
Save changes with one click
Show saved journal, add summary, new journal, exit
Buttons always visible at bottom (resize window freely)
Status bar shows the current journal and save status
Grizzly branding and professional look

Quick Start

From the repository root:

```sh
cd "Python Apps/Note taker"
python note_taker_gui.py
```
Enter title → start typing in the big box → click Save Changes → use other buttons as needed.
Requirements (both versions)

Python 3.8+
colorama (pip install colorama) — only required for console version (GUI does not need it)

Folder Location
https://github.com/cec406/Python-applications/tree/main/Python%20Apps/Note%20taker
About Grizzly System Engineering
Home-based in East Helena, Montana, we provide reliable IT solutions statewide:

Custom PC & server builds
Secure network setup (including Starlink)
Cybersecurity audits & penetration testing
Computer repair, data recovery, digital forensics
Custom applications, automation & scripting

Want a customized journaling app, secure note system, mobile version, Zoho integration, or AI-enhanced notes for your business? Get in touch — we serve Helena, East Helena, and all of Montana.
Made with 🐻 in the Montana mountains.
Authorized Use Only
These tools are for personal, private, and authorized use only.
No redistribution or modification without permission from Grizzly System Engineering.
