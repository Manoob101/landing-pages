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

Every issue I give a **severity** 0 to 4 (Nielsen scale). So team can fix the worst ones first , not waste time on small things.

| Severity | Meaning |
|---|---|
| 0 | Not a real problem, just my feeling |
| 1 | Cosmetic. fix if have time |
| 2 | Minor. user get confuse but can go forward |
| 3 | Major. user stuck or do wrong thing. fix soon |
| 4 | Blocker. user cant finish the task. must fix before release |

Also every issue say which **usability rule** its breaking. I used Nielsen 10 heuristics , this is the one most UX people use:

1. Visibility of system status - app should tell user whats happening
2. Match with real world - use words user know, not dev words
3. User control and freedom - easy to undo , go back
4. Consistency and standards - same thing should look and work same everywhere
5. Error prevention - stop the mistake before it happen
6. Recognition rather than recall - show the options, dont make user remember
7. Flexibility and efficiency - fast for pro users, simple for new ones
8. Minimal design - show only whats needed
9. Help users with errors - error message should say what wrong and how to fix
10. Help and documentation - help should be easy to find

## Summary

Worst problems on top. full details in Findings.

| # | Issue | Screen | Severity | Heuristic |
|---|---|---|---|---|
| | | | | |

## Findings

All findings follow same format:

```
### Short title of problem
Severity: 0-4
Heuristic: number + name
Where: screen > button or field
What happen: what I did and what I seen
Why its problem: how it effect the user
Fix: what to change
Screenshot: shots/xx-name.jpg
```
