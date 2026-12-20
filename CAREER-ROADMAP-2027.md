# Career roadmap: 21 Dec 2026 to 31 Jul 2027

Written 20 Dec 2026. This replaces the earlier plans in this repo (weekly-schedule, final-plan, one-page-overview) and the ones in the trackers and chats. Those files stay here for reference; follow this one.

**The plan in one line:** about 4.5 hours a day until 7 Jan (DSA, research papers, CTF prep), then about 2 hours of DSA on weekdays plus Saturday cyber during term, core Striver A2Z done by 11 Jul, AI after that.

## Why the earlier plans didn't stick

- Every version asked for 6.5 to 10 hours a day, starting from zero. The 30 Oct plan itself estimated the A2Z sheet at 350 to 400 hours.
- The start date moved 7 times between 1 Nov and 16 Dec.
- Between 12 and 18 Nov this repo got 105 commits of guides and packs, while the revision tracker got 1 problem (Two Sum, 18 Nov).
- Each miss turned into a full rebuild of the plan, when a smaller weekly target was what was needed.

## Rules

1. **Planning freeze until 14 Mar.** No new trackers, PDFs, repo files or redesigns. The plan changes only at the Sunday review.
2. **One tracker:** the Google sheet "DSA Revision Tracker (1-3-7-21)". Log every problem right after solving it. Codolio ticks are optional.
3. **Floor, not ceiling.** On a bad day, one Easy problem in 25 minutes counts. No zero weekdays for DSA.
4. **Never double up.** A short week sets next week's target to what you did plus 2. The end date slides; the daily hours don't grow.
5. **Stuck rule:** 25 min on an Easy, 40 on a Medium, then read the solution, close it, rewrite it, and log it as "needed solution".

## Phase 1: 21 Dec to 7 Jan (about 4.5 h a day)

| Block | Daily time | What |
|---|---|---|
| DSA | 1.5 h | Striver A2Z in order, starting at Step 1 |
| Research papers | 1.5 h | 1 paper a day from your shortlist (2 on a good day), notes in a fixed format |
| Cyber / CTF prep | 1 to 1.5 h until 28 Dec | Day-by-day list below; after the CTF, Saturday 2 h only |

### CTF prep for the college CTF on Tue 29 Dec

| Day | Focus | Do |
|---|---|---|
| Mon 21 Dec | Setup | Check your Kali VM, Burp Suite and CyberChef work; make a picoCTF account; solve 2 General Skills challenges |
| Tue 22 Dec | Encoding and crypto | base64, hex, ROT, XOR in CyberChef; Caesar and Vigenere; 3 picoCTF crypto challenges |
| Wed 23 Dec | Web 1 | Page source, cookies, robots.txt, Burp intercept and repeater; 3 web challenges |
| Thu 24 Dec | Web 2 | SQL injection login bypass, basic command injection; PortSwigger SQLi Apprentice labs |
| Fri 25 Dec | Forensics | file, strings, exiftool, binwalk, steghide; 3 forensics challenges |
| Sat 26 Dec | Network and Linux (2 h) | Wireshark: follow TCP stream, export objects; Linux find, grep, permissions |
| Sun 27 Dec | Timed practice (2 h) | 6 challenges across categories; put every command that worked into one cheat sheet |
| Mon 28 Dec | Light | Read the cheat sheet, check tools, sleep early. No new topics |
| Tue 29 Dec | **CTF day** | No DSA or paper target today |
| Wed 30 Dec | Write-ups (1 h) | Write up 2 or 3 solved challenges for your resume |

### Research papers (your share of about 12)

- **Pace:** 1 a day from 21 Dec, so about 12 by 2 Jan (no paper on 29 Dec).
- **Per paper (one page):** title, year, venue, method, dataset, results, limitations, how it relates to your problem.
- **3 to 7 Jan:** build the comparison table (advantages and disadvantages against your problem) and a one-page summary for your guide.

### DSA targets for Phase 1

| Week | A2Z steps | Logged by Sunday |
|---|---|---|
| 21 to 27 Dec | Step 1 Basics | 10 |
| 28 Dec to 3 Jan (CTF week) | Step 1 Basics | 22 |
| 4 to 10 Jan | Finish Step 1, Step 2 Sorting | 38 |

## Phase 2: 11 Jan to 11 Jul (college term, about 14 h a week)

| Day | Block | Time |
|---|---|---|
| Mon to Fri | DSA: next A2Z problems in order | 2 h |
| Mon, Wed, Fri from 1 Feb | Core CS: OS, DBMS, networks, OOP, one subject at a time | 30 min |
| Saturday | Cyber lab 2 h + DSA 1 h | 3 h |
| Sunday | Weekly review 30 min; LeetCode weekly contest from 7 Feb | 0.5 to 2 h |

### DSA targets (core A2Z: Easy and Medium only)

| Weeks | A2Z steps | Logged by end |
|---|---|---|
| 11 to 24 Jan | Step 3 Arrays | 70 |
| 25 Jan to 7 Feb | Step 4 Binary search | 95 |
| 8 to 14 Feb | Step 5 Strings | 108 |
| 15 to 28 Feb | Step 6 Linked list | 133 |
| 1 to 14 Mar | Step 7 Recursion | 153 |
| 15 to 21 Mar | Step 8 Bit manipulation | 167 |
| 22 Mar to 7 Apr | College exams: redos only, 20 min a day | 167 |
| 8 to 25 Apr | Step 9 Stack and queue | 190 |
| 26 Apr to 9 May | Steps 10 Sliding window, 11 Heaps | 215 |
| 10 to 23 May | Step 12 Greedy, start Step 13 Binary trees | 240 |
| 24 May to 6 Jun | Steps 13 Binary trees, 14 BST | 280 |
| 7 to 20 Jun | Step 15 Graphs | 315 |
| 21 Jun to 11 Jul | Step 16 DP (core A2Z done) | 350 |

The exam window (22 Mar to 7 Apr) comes from the older plan in this repo, not a college notice. Move that row when the real dates are out.

### Cyber: Saturday 2 h

| Saturdays | Topic | Done when you can |
|---|---|---|
| Jan | HTTP and Burp Suite, scanning and bash | Intercept and modify a request; read an nmap scan in a lab |
| Feb | SQL injection, then cross-site scripting | Solve the PortSwigger Apprentice labs for both |
| Mar | Access control and authentication, OWASP Top 10 review | Explain each Top 10 item with one example |
| Apr | Cryptography basics, packet analysis | Decode common encodings; follow a stream in Wireshark |
| May to Jul | One CTF challenge or TryHackMe room a week, with a write-up | 8 write-ups for your resume and interviews |

## Phase 3: 12 to 31 Jul

- Hard problems in arrays, graphs and DP; timed OA sets (generated/oa-simulation-packs.pdf); weekly contests.
- **AI starts here:** Python for data (NumPy, pandas), then machine learning basics, then the AI-security project in generated/ai-security-starter.

## Parked until core A2Z is done

- AWS Solutions Architect exam (required work for the faculty course still counts as college work).
- Codeforces, LLD and system design packs, Anki decks, new side projects.

## Checkpoints

**Every Sunday at 7 PM (30 min):** count the week's rows in the revision tracker against the target, do the redos it marks as due, and set next week's number (the target if you hit 80% or more, otherwise what you did plus 2). Write one line on what got in the way. No new plans.

**Readiness checks (every 3 to 4 months):**

| Date | DSA test | Cyber | Pass |
|---|---|---|---|
| 10 Jan | 3 Easy from Steps 1 to 2, 60 min, no hints | CTF write-ups done | 2 of 3 problems, 38+ logged |
| 14 Mar | 1 Easy + 2 Medium from Steps 3 to 7, 90 min | SQLi and XSS Apprentice labs done | 2 of 3, 150+ logged |
| 13 Jun | Timed OA set, 3 Medium, 90 min | 4+ CTF write-ups | 2 of 3, 300+ logged |

If a check fails, the next phase's weekly DSA target drops by a third. Nothing new gets added.
