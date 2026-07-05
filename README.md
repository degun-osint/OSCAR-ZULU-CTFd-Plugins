<div align="center">

# 🦏 CTFd Plugins by Oscar Zulu

**A collection of [CTFd](https://github.com/CTFd/CTFd) plugins built for running large, OSINT-flavored Capture The Flag events.**

Battle-tested on real CTFs (Medileak, Hunter Game, Le Bruit des Bottes…) and shared back to the community.

![CTFd](https://img.shields.io/badge/CTFd-3.8.x-c0392b?style=flat-square)
![License](https://img.shields.io/badge/license-GPL--3.0-555?style=flat-square)
![Made by degun](https://img.shields.io/badge/by-degun-c0392b?style=flat-square)

</div>

---

## 📦 The plugins

| Plugin | What it does |
| :--- | :--- |
| **[🗺️ Geo Challenges](https://github.com/degun-osint/geo_challenges)** | A new challenge type where players drop a pin on an interactive map instead of typing GPS coordinates. Perfect for GEOINT and geolocation challenges. **NEW** : Use point or polygon to define the flag area |
| **[✏️ Challatrou](https://github.com/degun-osint/CTFd-challatrou)** | A "fill in the blanks" challenge type — players complete the missing words or phrases in a text. Great for methodology, debriefs and guided reasoning. |
| **[🧪 Beta Tester](https://github.com/degun-osint/CTFd-Beta-Tester)** | Lets admins flag certain users as beta testers so they can access challenges *before* the official start time. Test your CTF live without spoiling the leaderboard. |
| **[⚙️ Bulk Challenge Manager](https://github.com/degun-osint/CFTd-bulk-challenge-manager)** | Bulk-edit challenges, schedule timed releases, add wrong-answer penalties & early-solver bonuses, and draw a prerequisite dependency map. The Swiss-army knife for large CTFs. |

---

## 🗺️ Geo Challenges

> A CTFd challenge type that uses a map instead of raw GPS coordinates.

Players place a marker on an interactive map; the answer is validated against a target location and tolerance radius. No more asking competitors to type `48.8584, 2.2945` by hand.

➡️ **[Repository](https://github.com/degun-osint/geo_challenges)**

## ✏️ Challatrou

> A "fill in the blanks" challenge type.

Players must correctly enter the missing words or phrases inside a provided text. Ideal for teaching methodology, validating step-by-step reasoning, or building narrative challenges.

➡️ **[Repository](https://github.com/degun-osint/CTFd-challatrou)**

## 🧪 Beta Tester

> Give selected users early access to challenges.

Designate certain players as beta testers who can reach challenges before the official CTF start time — so you can validate flags, hints and infrastructure on the live instance without exposing everything to everyone.

➡️ **[Repository](https://github.com/degun-osint/CTFd-Beta-Tester)**

## ⚙️ Bulk Challenge Manager

> Manage challenges *en masse* — plus scoring and scheduling features core CTFd doesn't ship.

- **Bulk edit** name, category, value, attempts, state, flags across many challenges at once
- **Wrong-answer penalties** (fixed or % of value)
- **Early-solver bonuses** for the first *N* solvers
- **Timed availability** — auto-reveal challenges on a schedule
- **Dependency map** — an interactive Cytoscape graph of prerequisites

Scores reconcile cleanly with the native scoreboard (penalties/bonuses are written to CTFd's `Awards` table).

➡️ **[Repository](https://github.com/degun-osint/CFTd-bulk-challenge-manager)**

---

## 🔧 Installation (general pattern)

All plugins follow the standard CTFd plugin install. From your CTFd root:

```bash
cd CTFd/plugins
git clone https://github.com/degun-osint/<plugin-repo>.git
# restart CTFd — plugins create their own tables on first load
```

Refer to each repository's README for the exact folder name and any specifics.

> ⚠️ These plugins are tested against **CTFd 3.8.x** and rely on internal CTFd APIs that can change between minor versions. Check compatibility before deploying on a different release.

---

## ☕ Support

If these plugins save you time on your next event, you can [buy me a coffee on Ko-fi](https://ko-fi.com/D1D11CYJEY). It keeps the rhino caffeinated.

## 📄 License

Released under the **[GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0)**, unless stated otherwise in a given repository.

---

<div align="center">

Made with 🦏 by **[degun](https://github.com/degun-osint)** · from [Oscar Zulu](https://oscarzulu.org) OSINT Crew

</div>
