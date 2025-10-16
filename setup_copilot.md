DiscordServerBuilder — Copilot Setup Prompt

> **Purpose:**  
> Instruct GitHub Copilot to automatically create the full development-ready folder tree, placeholder files, and Git initialization for the **DiscordServerBuilder** project.

---

## ⚙️ Project Summary
Build a modular Discord bot framework (Python 3.12 + discord.py 2.6.x)  
that dynamically constructs and maintains a full Discord server structure from JSON configuration.  
Integrations: Supabase (PostgreSQL + Storage w/ RLS), Railway for live deployment.  

---

## 🧱 Required Structure

Copilot — create the following directory and file tree:

DiscordServerBuilder/
│
├── src/
│ ├── core/{env.py,config.py,log.py,error.py,perms.py}
│ ├── modules/
│ │ ├── builder/{roles.py,cats.py,chans.py,wipe.py,audit.py}
│ │ ├── moderation/{verify.py,mute.py,warn.py,ban.py,modlog.py}
│ │ ├── xp/{core.py,board.py,reward.py,decay.py}
│ │ ├── logger/{message.py,join.py,audit.py,errors.py}
│ │ ├── onboarding/{welcome.py,goodbye.py}
│ │ ├── automation/{react.py,trigger.py,role.py}
│ │ ├── scheduler/{task.py,cron.py}
│ │ └── reporting/{report.py,export.py,stats.py}
│ ├── planner/{plan.py,diff.py}
│ ├── executor/{exec.py,queue.py}
│ ├── cli/dsb.py
│ ├── supabase/{outbox.py,sync.py}
│ ├── observability/{metrics.py,mirror.py}
│ ├── schemas/config.json
│ ├── bot.py
│ └── main.py
│
├── data/{config.json,logs/,reports/,backups/,queue/}
│
├── README.md
├── CHANGELOG.md
├── CODEMAP.md
├── CODE_REVIEW.md
├── ARCHITECT_REVIEW.md
├── .env
├── requirements.txt
├── .gitignore
└── build_manifest.json

yaml
Copy code

Each `.py` file may contain a simple `pass` statement.  
Initialize a new Git repository, make the first commit, and set up a `.gitignore` for Python + logs + `.env`.

---

## 🧰 Environment Setup
Copilot — also include:
- Default `.env` template (DISCORD_TOKEN, GUILD_ID, SUPABASE_URL, SUPABASE_KEY, etc.)
- Empty `requirements.txt` placeholder.
- Comment headers in `README.md` describing the project purpose.

---

## 🪄 Tasks to Perform Automatically
1. Create all directories and placeholder files exactly as above.  
2. Write minimal headers in `.py` files (docstring + `pass`).  
3. Generate `.gitignore` for Python, venv, logs, and build folders.  
4. Run `git init`, add all files, and commit with message:  
   `"Initial dev-live structure for DiscordServerBuilder v1.2.0"`.  
5. Print confirmation summary once done.

---

## ✅ Follow-Up
After build:
- Push repo to GitHub (`git remote add origin https://github.com/<yourusername>/DiscordServerBuilder.git`)  
- Use Railway for live deployment (`railway init && railway up`)

---

> 💡 *Copilot, please generate all folders, empty Python files, governance docs, and initialize Git exactly as described above.*
