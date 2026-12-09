# 🧹 Telegram-AntiPublic

<div align="center">

**A Telegram bot that keeps an `email:password` list unique**

Send pairs as chat text or as a `.txt` upload. The bot validates each line, drops anything already stored in its SQLite database, and returns only the pairs that were new.

[![Python](https://img.shields.io/badge/Python-3.6%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![aiogram](https://img.shields.io/badge/aiogram-2.x-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://docs.aiogram.dev/)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram_Bot_API-long_polling-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![License](https://img.shields.io/badge/License-GPL--3.0-2C4F7C?style=for-the-badge&logo=gnu&logoColor=white)](LICENSE)

[Features](#-features) · [How it works](#-how-it-works) · [Project Structure](#-project-structure) · [Usage](#-usage) · [Safety](#-safety--limitations) · [License](#-license)

</div>

---

## 📑 Table of Contents

- [Features](#-features)
- [How it works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Requirements & Installation](#-requirements--installation)
- [Usage](#-usage)
- [Safety & Limitations](#-safety--limitations)
- [License](#-license)

---

## ✨ Features

| | Capability | Where it lives |
| :-- | :-- | :-- |
| 📥 | Accepts a chat message containing one or more `email:password` pairs, one per line | `handle_message`, `ContentType.TEXT` |
| 📄 | Accepts a `.txt` document and reads it line by line | `ContentType.DOCUMENT` → `document.download()` |
| 🔍 | Keeps only lines shaped like `email:password` | regex `[^@]+@[^@]+\.[^@]+:[^:]+` |
| 🧼 | Skips pairs already present in the database | `SELECT COUNT(*) FROM data WHERE email = ? AND password = ?` |
| 📤 | Returns the pairs added by this message as `unique_lines.txt` | `message.answer_document` |
| 🧮 | Reports how many lines were processed and how many were new | reply caption |
| 🔌 | Long polling only — no webhook, no inbound port | `executor.start_polling(dp, skip_updates=True)` |
| 🚫 | Never authenticates anywhere: a pair is checked for shape, not validity | `main.py` contacts nothing but the Bot API |

---

## 🔄 How it works

```mermaid
flowchart LR
    U["Telegram user"] -->|"text or .txt"| D{"aiogram dispatcher"}
    D -->|"text"| S["split message on newline"]
    D -->|"document"| X{"name ends with .txt?"}
    X -->|"no"| R["reply: text files only"]
    X -->|"yes"| DL["download into working directory"]
    DL --> RD["read all lines"]
    S --> P["split each line at the first colon"]
    RD --> P
    P --> V{"matches email:password regex?"}
    V -->|"no"| SK["skip silently"]
    V -->|"yes"| Q{"pair already in data?"}
    Q -->|"yes"| SK
    Q -->|"no"| INS["INSERT INTO data"]
    INS --> OUT["unique_lines.txt + counts"]
```

1. **Startup** — creates `antipublic.db` and the table `data(email TEXT, password TEXT)` if they do not exist, then recursively deletes every file under `documents/`.
2. **Receive** — the aiogram dispatcher hands over a text message or a document.
3. **Normalise** — text is split on `\n`; a `.txt` document is downloaded into the working directory and read line by line; any other document type is rejected.
4. **Parse** — each line is split at the first `:` into email and password, and both parts are stripped.
5. **Validate** — the line must match `[^@]+@[^@]+\.[^@]+:[^:]+`; lines that do not are dropped without feedback.
6. **Check** — an exact `(email, password)` lookup against the `data` table.
7. **Store** — new, valid pairs are inserted and collected for the reply.
8. **Reply** — if at least one pair was inserted, the bot uploads `unique_lines.txt` with counts; otherwise it answers with a short "no unique records" message.

---

## 📂 Project Structure

```text
Telegram-AntiPublic/
├── .gitignore        # standard Python ignore rules
├── LICENSE           # GNU GPL v3.0, verbatim license text
├── README.md         # this document
├── main.py           # the whole bot: handlers, validation, SQLite writes
└── requirements.txt  # two lines: aiogram, sqlite3
```

These five files are the entire repository. No database, credential list, or token is committed — `git ls-files` returns nothing else.

---

## 🧰 Requirements & Installation

| Requirement | Detail |
| :-- | :-- |
| Python | 3.6+ — `main.py` uses f-strings and `os.environ` |
| aiogram | **2.x** — the code imports `aiogram.contrib.fsm_storage.memory` and starts with `executor.start_polling`; aiogram 3 removed `aiogram.contrib` and replaced the executor entry point (aiogram 2→3 migration guide) |
| SQLite | ships with Python; the bot creates `antipublic.db` on first start |
| Bot token | issued by [@BotFather](https://t.me/BotFather), passed as the environment variable `token` |
| `keepalive` module | **not included** — `main.py` runs `from keepalive import *` and calls `keep_alive()` before polling, so the tree as published stops at import with `ModuleNotFoundError` |

```bash
git clone https://github.com/4q4r/Telegram-AntiPublic.git
cd Telegram-AntiPublic
python -m venv .venv && source .venv/bin/activate
pip install "aiogram<3"
```

`requirements.txt` lists `aiogram` unpinned and `sqlite3`. `sqlite3` is a standard-library module, so that file adds no third-party package beyond aiogram; installing it without a cap resolves aiogram 3.x, which cannot import this code as written.

Provide a module named `keepalive` that defines `keep_alive()` — the call sits immediately before polling starts — or remove those two references from `main.py`.

---

## 🚀 Usage

Start the bot from the project root, because `antipublic.db` and `documents/` are resolved relative to the working directory:

```bash
export token="YOUR_BOT_TOKEN"
python main.py
```

The variable name is lowercase `token`, read with `os.environ['token']`; when it is unset, the process stops with `KeyError: 'token'`. The token is never written to disk.

### Input formats

| Input | Format | Handling |
| :-- | :-- | :-- |
| Chat text | one `email:password` per line | split on `\n` |
| Document | `.txt` only, up to the 20 MB Bot API download limit cited in the bot's own `/start` text | downloaded and read line by line |
| Any other document | `.csv`, `.pdf`, images, … | rejected, see replies below |
| Line without a colon | `user@example.com` | dropped silently |
| Line failing the regex | `not-an-email:secret` | dropped silently |

Example message:

```text
alice@example.com:example-password
bob@example.com:another-example
```

### Commands and replies

| Trigger | Response |
| :-- | :-- |
| `/start` | welcome text describing the accepted input and the 20 MB document limit (Russian) |
| new pairs found | `unique_lines.txt` containing only the pairs inserted by this message |
| caption of that file | `📝 Обработано N записей` and `💫 Уникальных записей: M` |
| nothing new | `Нет уникальных записей 😢` |
| non-`.txt` document | `❌ Извините, но я умею обрабатывать только текстовые файлы.` |

The reply never contains the whole table — only the pairs that were new in that message. To read the full set, query `antipublic.db` directly.

---

## 🔒 Safety & Limitations

> **Authorized use only.** The bot ingests credential pairs, stores them in plaintext, and echoes the new ones back to the sender. Run it only on accounts and data you own or are explicitly permitted to test. Processing third-party accounts or leaked lists you have no permission to handle is outside the supported use of this repository and may be illegal where you live.

- **No authentication of any kind.** A pair is never tested against a mail provider, VPN, or any other service; only its shape is checked. The tool cannot tell you whether a password works, and `main.py` contacts nothing except the Telegram Bot API.
- **No access control.** There is no user-ID check, no allowlist, and no rate limit. Anyone who can message the deployed bot can submit pairs and receive the newly inserted ones. Reachability has to be restricted at the deployment level; the code does not do it.
- **Plaintext at rest.** The `data` table stores `email` and `password` as plain `TEXT` columns — no hashing, no encryption, no file permissions beyond the operating system's defaults.
- **The tree is not runnable as published.** The imported `keepalive` module is absent from the repository, and `requirements.txt` does not pin aiogram to 2.x.

### What is stored, and where

| Artifact | Location | Lifetime |
| :-- | :-- | :-- |
| SQLite database | `antipublic.db` in the working directory | persists across restarts |
| Downloaded `.txt` uploads | working directory, filename chosen by aiogram | persist — the code never deletes them |
| Previous contents of `documents/` | `documents/` | deleted at every startup |
| Bot token | environment variable `token` | process memory only |

If `documents/` does not exist, `os.walk` yields nothing and startup continues silently; the deletion is best-effort housekeeping, not a guarantee that other files are gone.

- **Duplicates are exact pairs.** The same email with a different password becomes a second row. There is no `UNIQUE` constraint, so two instances sharing one database file can both insert the same pair.
- **No export, pagination, or `/list` command.** The only read path is the per-message reply, or opening the database yourself.
- **Synchronous SQLite calls inside async handlers.** Long batches block the event loop while they run, so a large upload delays every other update until it finishes.

---

## 📄 License

Released under the [GNU General Public License v3.0](LICENSE). The `LICENSE` file contains the full, unmodified license text; no separate copyright notice is added by this repository.
