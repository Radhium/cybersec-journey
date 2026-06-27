**DOCUMENT 1**

# Cybersec Journey — Session Log

_Claude fills this. Radhium saves it. Upload every session._

> This document is Claude's only memory of session history across conversations. It must be accurate and complete. Keep the last 3 session entries. Older entries are deleted once a 4th session is added.

---

## Program Snapshot

| **Student:** Radhium | **Started:** June 25, 2026 |
|----------------------|---------------------------|
| **Current Week:** Week 2 | **Current Phase:** Phase 1 — Foundations |
| **Current Focus:** How the Internet Works | **Target:** Professional-ready by December 2026 |

| **Last Session Date:** June 27, 2026 | **Last Session Type:** Setup (pre-program) |
|--------------------------------------|-------------------------------------------|
| **Next Session Type:** LAB | **Next Immediate Task:** Start TryHackMe Pre-Security path — first room |

| **Total Sessions:** 1 | **Next Commit Title:** S--2: Lab--1 |
|-----------------------|-------------------------------------|

---

## Week Progress Tracker

| Week | Focus | Status | Milestone |
|------|-------|--------|-----------|
| 1 | Environment Setup | ✅ COMPLETE | All tools installed, GitHub repo live |
| 2 | How the Internet Works | 🔄 IN PROGRESS | Read and explain any Wireshark packet. Pass THM Pre-Security path |
| 3–4 | OS + Security Fundamentals | ⬜ NOT STARTED | Comfortable in Linux terminal without lookups |
| 5–6 | Python + CTF Intro | ⬜ NOT STARTED | 2 Python tools built. 5 CTF challenges solved |

---

## Session Entries

_Most recent at the TOP. Keep last 3 only. Claude fills one block per session._

---

**SESSION 1 — Most Recent**

| **Date:** June 25–27, 2026 | **Duration:** Long (multi-day setup) |
|---------------------------|--------------------------------------|
| **Session Type:** Setup | **Mode Stayed Clean?:** Yes |
| **Focus:** Environment | **Phase:** Pre-program |
| **Branch:** main | **Commit Title:** Set: 1 -- Initial Structure |

> **WHAT WAS ACCOMPLISHED**
>
> - Upgraded Kali Linux to 2026.2 (kali-rolling), kernel 6.18, confirmed healthy
> - Installed Metasploitable 2 in VirtualBox with Host-only adapter (deferred boot to Week 9-10 — running two VMs simultaneously caused system freeze)
> - Installed Wireshark with Npcap, Obsidian, and VSCode on Windows host
> - Created accounts on TryHackMe, HackTheBox, and PortSwigger Web Academy using ProtonMail
> - Created GitHub repo `cybersec-journey` at github.com/Radhium, cloned into Kali, pushed initial structure with README
> - Configured Git in Kali under username Radhium with Gmail (ProtonMail switch left as Radhium's decision)

> **DECISIONS MADE THIS SESSION**
>
> - Metasploitable 2 will only be started during Week 9-10 exploitation labs — never run both VMs simultaneously to avoid system freeze on 16GB RAM machine
> - ProtonMail used for all security platform accounts for identity separation
> - GitHub username: Radhium — consistent handle across all platforms

> **WHAT IS UNFINISHED / BROKEN**
>
> - Nothing. Week 1 is fully complete.

> **RISKS OR FLAGS**
>
> - System has 16GB RAM — running Kali + Metasploitable simultaneously causes freeze. Always power off Metasploitable when not in active exploitation lab.

> **COMMIT MESSAGE — copy this exactly**
>
> ```
> S--1: Setup--1
>
> Kali 2026.2 upgrade confirmed| Metasploitable 2 installed (deferred)| Wireshark + Obsidian + VSCode installed| THM + HTB + PortSwigger accounts created| GitHub repo initialized and pushed|
> ```

> **EXACT NEXT TASK**
>
> LAB session: Go to TryHackMe → enroll in Pre-Security path → complete the first room. Paste what you learned to Claude afterward.

---

_SESSION 2 and SESSION 3 entries will appear here as the program progresses._

---

## Permanent Decisions Archive

| **Decision** | **Made In** | **Reason — Never Change Because...** |
|-------------|-------------|--------------------------------------|
| Never run Kali + Metasploitable simultaneously | S--1 | 16GB RAM causes full system freeze. Metasploitable boots only during Week 9-10 labs. |
| ProtonMail for all security platform accounts | S--1 | Identity separation from personal life. Consistent security persona. |
| GitHub username: Radhium everywhere | S--1 | Consistent public handle builds reputation. Employers search platform profiles. |
| Simple main branch only (no GitFlow) | S--1 | Solo learning repo — GitFlow is overkill. One branch, clean commits, push daily. |

---

_End of Document 1 — Session Log — v1 · June 27, 2026_
