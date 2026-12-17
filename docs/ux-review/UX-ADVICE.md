# UX Advice - Floating Gates App

By Manuranga , 17 Dec 2026

## Intro

This file is my UX review of app.floating-gates.com. I used the app like a brand new user, made a fresh account with Google on the Basic (free) plan and tried to set up a factory from zero. No help from docs. Just what I see on screen.

Main question I asked on every screen: **"Do I know what to do next?"** If answer is no , I wrote it down here.

I also checked some things with the enterprise account (Revisions, Projects, Huckster) because Basic user cannot see them.

How I tested:
- Browser: Brave on macOS
- Plan: Basic (free) new account + existing enterprise account
- Test files: NIST STEP + PDF files (normal use) and ClutchContainement files (Revisions)

How to read this file:
- Every point have a screenshot from `shots/` folder (same place as this file)
- First I write what happen, then why its a problem, then the fix
- Points are in the order a new user will hit them, start from login page


## How I rate issues

Every issue get a **severity** from 0 to 4 (Nielsen scale). So the team can fix worst ones first.

| Severity | Meaning |
|---|---|
| 0 | Not really a problem |
| 1 | Cosmetic. Fix if there is time |
| 2 | Minor. User get confused but can continue |
| 3 | Major. User get stuck or do wrong thing. Fix soon |
| 4 | Blocker. User cannot finish the task. Fix before release |

Every issue also say which **usability rule** it break. I used Nielsen 10 heuristics:

1. Visibility of system status - app should tell what is happening
2. Match with real world - use words the user know
3. User control and freedom - easy undo and go back
4. Consistency and standards - same thing look and work same everywhere
5. Error prevention - stop mistakes before they happen
6. Recognition rather than recall - show options, dont make user remember
7. Flexibility and efficiency - fast for experts, simple for new users
8. Minimal design - only show what is needed
9. Help users with errors - clear error message and how to fix
10. Help and documentation - help is easy to find

## Summary

Top problems first. Full details in Findings below.

| # | Issue | Screen | Severity | Heuristic |
|---|---|---|---|---|
| | | | | |

## Findings

Each finding use this format:

```
### Short title of the problem
Severity: 0-4
Heuristic: number + name
Where: screen > button or field
What happen: what I did and what I saw
Why its problem: how it hurt the user
Fix: what to change
Screenshot: shots/xx-name.jpg
```

