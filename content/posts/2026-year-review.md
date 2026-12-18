---
title: "2026 in Review"
date: 2026-12-18
draft: false
tags: ["Year in Review"]
image: "/thumbnails/2026review.png"
description: "Twelve certifications, fourteen CTFs, thirteen talks and forty-nine weekly logs. What 2026 looked like from the inside."
---


I started 2026 by spending two hours trying to remember the master password to my password manager. I had changed it right before a long break and couldn't remember why, or what to. It felt like a fair test of how rusty I'd become.

The plan for the year was simple: get back into a rhythm and write down what happened every week, whether the week went well or not. The weekly logs were meant to keep me honest. Looking back through all of them, they did more than that. They turned a year that felt like a blur into something I can actually read.

This is what's in them.

## The year in numbers

- **12** certifications
- **13** talks delivered, against a goal of 12
- **21** blog posts
- **14** CTFs authored for, with **80+** challenges
- **2** CTFs organised and run: 31 Nights of r00t and the East Africa Intervarsity CTF
- **1** platform built and launched: Dojo
- **30** HTB Uganda sessions, from the chapter's very first meetup to the last of the year
- **2nd** globally in a threat hunting competition, and **4** first bloods in a CTF
- **49** weekly logs, one for every week I said I'd write

{{< year-strip year="2026" >}}

## Certifications

![The twelve certifications of 2026](https://gist.github.com/user-attachments/assets/689ceb18-d5cf-4ece-aae8-0c60abdfd05c)

Twelve sounds like a lot, and some of them were. Others were a voucher I'd forgotten about and an afternoon.

| Certification | Issuer |
|---|---|
| Certified Social Engineering Defense Practitioner (CSEDP) | The SecOps Group |
| Certified Network Security Practitioner (CNSP) | The SecOps Group |
| Certified Blue Team Practitioner (CBTP) | The SecOps Group |
| Junior Penetration Tester (eJPT) | INE |
| Certified Cloud Associate (ICCA) | INE |
| Practical Network Penetration Tester (PNPT) | TCM Security |
| Certified Red Team Analyst (CRTA) | CyberWarfare Labs |
| Certified API Security Analyst (CASA) | APIsec University |
| APIsec Certified Practitioner (ACP) | APIsec University |
| Certified Junior Cybersecurity Associate (CJCA) | Hack The Box |
| Certified Penetration Testing Specialist (CPTS) | Hack The Box |
| Certified Professional Penetration Tester (eCPPT) | INE |

The honest breakdown:

- **The ones that mattered most:** CPTS and PNPT. Both are hands-on exams that end in a full report, and both take real time to prepare for. eCPPT closed out the year in December, so the last cert of 2026 was a practical one too. I wrote reviews of [PNPT](https://blog.lordsudo.com/posts/pnptreview/) and [CPTS](https://blog.lordsudo.com/posts/htb-cpts-review/), and of [CJCA](https://blog.lordsudo.com/posts/htb-cjca-review/) too.
- **The surprise:** the SecOps Blue Team exam in the first week of the year. I don't do blue team work professionally, but months of HTB Sherlocks had quietly done the preparation for me.
- **The quick ones:** eJPT was a voucher I'd forgotten I had; I sat it on a whim and passed in under four hours. ICCA took thirty minutes. They validated what I already knew rather than teaching me anything new, and that's fine.
- **The letdown:** CRTA. For an exam billed as red team, it was thin on Active Directory privilege escalation. Worth it for the voucher, not one I'd recommend on its AD content.

## Talks

At the start of the year I set myself a goal of twelve talks. The twelfth was in November, and a thirteenth came in December: three HTB chapters, a CTF webinar, a conference panel, a training and an open-source community.

| When | Where | Session |
|---|---|---|
| February | HTB Kenya | Mongobleed Sherlock walkthrough |
| February | HTB Uganda | Labs and Academy 101 |
| March | HTB Uganda | The Hacker's Handbook: Documentation and Reporting |
| March | CTFZone webinar | Where Next for CTFs? |
| May | HTB Zimbabwe | FortySeven-1: building a threat actor profile |
| May | HTB Kenya, first in-person meetup | NTDS.dit dumping and triage |
| May | HTB Zimbabwe | The Hacker's Notebook |
| May | HTB Uganda | CrownJewel 1 walkthrough |
| June | Africa CyberSecurity Congress 2026 (online panel) | Beyond the Scoreboard: Using AI and CTFs to Build a Career That Lasts |
| October | UCC CyberStars 2026 | Training session |
| November | HTB Uganda | A Field Guide to HTB Certifications |
| November | OSCKampala | From Passwords to Agents |
| December | HTB Uganda (panel) | No Shortcuts, Just Shells: Reality of a CyberSec Career |

Two stand out. The HTB Kenya Mongobleed session got postponed to 10pm, and thirty people stayed until the end anyway. And the [first in-person HTB Kenya meetup](https://blog.lordsudo.com/posts/htbkenyairlmeetup/), where I finally put faces to names I'd known online for years. Online sessions are where most of the work happens, but that day reminded me what they're missing.

The UCC CyberStars training was a full circle moment. I won the first edition of that CTF in 2022. This year I was back, for the second time, preparing the people who will compete in it.

## CTF authoring

Fourteen events and roughly eighty challenges.

Those events made me level up. At the start of the year my challenge repo was mostly OSINT and cryptography. Writing for this many CTFs pushed it out into web, reversing, steganography, forensics, boot2root and more. Mobile and pwn are still the tough ones, but maybe they'll come along soon too.

1. UCC Cyber Stars Uganda 2026
2. CenteHack CTF 2026
3. r00t rush CTF
4. 31 Nights of r00t CTF
5. IPT 2025/26 CTF Final
6. East Africa Intervarsity Quals and Finals
7. AFRICC Quals CTF
8. BIC DEFCON 34 CTF
9. CyBlack UK CTF 2026
10. Dirtbags & Flags CTF 2026
11. ECOWAS CTF 2026
12. Cyber Premier League, Tanzania
13. 0xfun CTF 2026
14. MKU/Zetech CTF 2026

The first one set the tone. My OSINT challenge for 0xfun, [The Sands of Time](https://blog.lordsudo.com/posts/sandsoftime/), got 17 solves in 48 hours, and a few players had strong opinions about the difficulty. A week later, players at another CTF complained about the rabbit holes in one of my challenges. The rabbit holes were the point. Watching people hit friction exactly where you designed it, and hearing about it, is the most useful feedback an author gets.

### The two I ran

**East Africa Intervarsity CTF**, built with the CTFZone Labs team for university students across the region. We announced it in May. The quals ran for 48 hours at the end of July, and the top five teams solved every challenge. Hard enough to separate the field, fair enough that the best teams could finish clean: that balance is the whole job. The finals ran for 24 hours straight in August, and I stayed up for all of it.

**31 Nights of r00t**, a month-long CTF through October, ending in an in-person finale at Hack House Africa. It overlapped with two exams, a training session and platform work, which made October the busiest month of the year. The full story is in the [recap](https://blog.lordsudo.com/posts/31nightsrecap/).

## Community

HTB Uganda held its first meetup in February and 70+ people showed up. By the second session we had 45+, and somewhere around the fifth it stopped feeling like something I was holding up and started running on its own. Thirty sessions later, it has guest speakers from other chapters, a cohost who can run it without me, and a regular crowd that keeps bringing people along. The last session of the year was a panel, No Shortcuts, Just Shells, and I sat on it instead of running it. From the first meetup on 21 February to that, it was a full ride.

I also watched HTB Zimbabwe hold its first meetup in April, and spoke at two of its sessions after that. Seeing new chapters start in the region is one of the better parts of this work.

## Writing

Twenty-one posts. Two of them turned into series:

- **[Human Psychology Is the Exploit](https://blog.lordsudo.com/posts/aisocialengineering1/)**, three parts and about 10,300 words on why social engineering works, why people comply even when something feels wrong, and why knowing about attacks doesn't make you immune.
- **[The identity series](https://blog.lordsudo.com/tags/identity-security/)**, three parts: [How Do You Know It's You?](https://blog.lordsudo.com/posts/howdoyouknowitsyou/), [What Good Looks Like](https://blog.lordsudo.com/posts/whatgoodlookslike/), and [The Attacker's Playbook](https://blog.lordsudo.com/posts/identity-attacker-playbook/), looking at identity from the question itself, then the defender's side, then the attacker's.

The rest ranged from exam reviews to [Curiosity Doesn't Age Out](https://blog.lordsudo.com/posts/curiositydoesntage/), a short piece that came out of a midnight Discord conversation with someone who's been in this field far longer than me and is still in the lab because he's curious.

The blog itself changed too. The Arsenal section went live in May with two OSINT recon mindmaps, the weekly logs moved to their own section, and in November the whole site got a redesign.

## Building

**Dojo**, the CTF platform, went live this year. It started with jeopardy challenges from the events I authored for, and in September it gained full boot2root labs, so machine-style challenges now sit alongside them. In October I reworked its infrastructure while 31 Nights of r00t was still running.

Dojo had been a long time coming. Seeing it go live, and then running 31 Nights of r00t on it successfully, was enough for me to keep building. I've got more plans to improve and grow it in 2027. It's just the beginning.

## Active Directory

The other goal I set in January had no finish line: keep studying Active Directory, all year. It shows up in more weekly logs than anything else. It started with the ASYNC Security Labs course and unauthenticated enumeration, moved through dMSA in Windows Server 2025 and NTDS.dit (which became my talk at the first in-person HTB Kenya meetup), carried on through a Season 11 Windows box that landed right in the middle of it, and narrowed in November to attacking AD from PowerShell alone. Some weeks it moved slowly, but it never stopped, and it paid off: in the Season 11 machines, and in PNPT, CPTS and eCPPT.

## Back in the arena

Most of this year I was on the author's side of the scoreboard. In December I played again, two competitions in one week, and found out I'd missed it.

- **HTB Ambassadors World Cup CTF:** 13 of 20 challenges solved, with 4 first bloods. Coming back in cold, the first blood notifications hit exactly the way I remembered.
- **From Azure Identities to Patient Records**, a threat hunting competition by Threat Hunting Labs: **2nd globally**. I got in through a giveaway. It was the more interesting of the two: Azure from the defender's side, after a year of looking at identity mostly as an attacker.

## Hands-on

I played through all of HTB Season 11, thirteen machines ending on BlockSynergy (Insane), and cleared every Very Easy Sherlock in a single week in April. From Season 11 on, I wrote each writeup the moment I finished the box, so they'd be ready to publish when the machine retired instead of piling up as "I'll document it later."

## What didn't go to plan

- **Azure.** I spent most of March on Azure and Entra ID, planned an exam, paused it for another cert, and never came back to it. The knowledge stuck; the exam didn't happen.
- **CDSA.** I finished the course path in April during a limited access window and haven't sat the exam yet.
- **Writeup backlogs.** 31 nights of r00t CTF writreups are still sitting in my notes. (Try and get them out early next year)
- **Week 8**, which my machine decided to spend broken.

## What I learned

- **A routine beats forcing goals into a chaotic week.** The year only started working once I blocked out the same time for the same work, every week.
- **Rest weeks pay for themselves.** I took three on purpose. The weeks after each one were some of the most productive of the year: a cert pass, the CPTS path finished in a week, and two talks.
- **Document while it's fresh.** Writing up a machine the moment it's solved is the only way the writeup actually gets written.
- **Teaching is the fastest way to find the gaps in what you know.** Every talk this year forced me to understand something properly.
- **Show up in person when you can.** The faces behind the usernames change the relationship.
- **Keep playing.** Authoring and running events is rewarding, but competing again in December reminded me why I got into this in the first place.

## 2027

I'm still brainstorming. Nothing for next year is concrete yet, and I'd rather not write down plans I haven't committed to. Dojo is the one thing I know will keep growing. The rest I'll share when it's real.

Thank you to everyone who came to a session, played a challenge, read a log, or sent a message after a post. Especially the HTB Uganda regulars, who turned up week after week.

Forty-nine logs, and the last one ended on a pass. Now I'm going to touch grass until further notice.

*One year, written down a week at a time.*
