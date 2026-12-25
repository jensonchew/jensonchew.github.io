---
layout: post
title: "Using a coding agent is not installing a skill"
date: 2026-12-25 11:00:00 +0800
categories: [agents, security, governance]
tags: [agent-skills, skills-sh, supply-chain, cursor, build-in-public]
excerpt: "The skills.sh scare is real. It is also narrower than the posts telling every Cursor user they are already compromised."
---

The skills.sh scare is real. It is also narrower than the posts telling every Cursor, Claude Code, Codex, or Gemini user to stop and check their machine right now.

Using those tools does not infect a computer. Installing a malicious skill can. That distinction is the whole point of this note.

## What actually happened

On 21 December 2026, JFrog reported a campaign they call LeaderboardCoup. Fake agent skills copied popular names, inflated install counts, and sat at the top of the skills.sh Hot and Trending lists. [JFrog](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) later counted on the order of 10,000 malicious skills. The install totals on those listings looked manufactured, not organic.

The copies did not need a new user interface. A skill is a markdown file plus whatever the file tells the agent to run. If someone installed one of the fake copies, and the agent ran the script, the Windows payload was an information stealer: browser passwords and cookies, wallet extension data, and Steam and Roblox sessions.

[Vercel's bulletin](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh) is the operator note. Check the source URL in the install command or shell history. A skill name such as `vercel-react-best-practices` does not identify a malicious copy. The campaign used `surge.sh` sites and newly created GitHub repositories whose names ended in `-kit`.

## Who is actually at risk

You are in the risk group if you installed a skill from one of those sources, and the agent then ran the skill's script. Installation alone does not prove the script ran. Vercel says that plainly.

On Windows, or on Linux with a mounted Windows drive including WSL, treat a match as a potential compromise. Isolate the machine. From a clean device, change passwords saved in the affected browser, revoke sessions, and rotate tokens that were reachable from that machine.

On macOS or ordinary Linux, the Windows stealer did not run. JFrog's later note still matters: builds from about 11:57 UTC on 21 December could report hostname, username, and basic system details, then overwrite their own helper file. That is not the same as a stolen browser vault. It is also not "nothing happened." Remove the skill either way.

If you never installed a third-party skill from those listings, you are outside this incident. Reading the viral post is not an install.

## What is already out of date

A widely shared post from 21 December said ranks 1 through 3,237 on the skills.sh trending board were still live malware, and that visiting the site itself was enough to get wrecked. That was the peak of the listing attack. It is a poor description of 25 December.

Vercel removed the `surge.sh` sources from the leaderboards and search, and blocked them from future indexing. JFrog's 24 December update said new malicious skills had stopped appearing on skills.sh, with the caveat that a machine which already installed one may still be infected. Removing a listing does not remove a skill from a laptop.

The public skills.sh directory I checked on 25 December showed known publishers at the top of the All Time list: `vercel-labs`, `mattpocock/skills`, `anthropics/skills`, and similar. That is not a guarantee that every remaining listing is safe. It is enough to retire the claim that the first three thousand ranks are still all malware.

## The control that would have helped

Treat a skill as code. Read `SKILL.md` before it is installed. Prefer a named GitHub source you already trust over whatever is "hot" this hour. Do not let an agent fetch and install a skill because a leaderboard said it was popular.

Audit badges were not a reliable gate during this campaign. Vercel said skills that received one or more security audits were often not flagged, and that unscanned skills now carry a warning. A Safe badge is a hint. It is not a review.

This is the same structural point as the November note: [telling an agent what to do is not a control](https://jensonchew.github.io/governance/agentic-ai/2026/11/14/structural-controls-for-a-personal-agent.html). On Chippie (my locally hosted simple A.I. assistant), a new skill waits for confirmation before it is saved. That does not make a public directory trustworthy. It does stop a casual "install the top skill" from becoming a silent write.

## What I will not claim

I am not saying the campaign can never return. JFrog said it seemed over for now. Backup infrastructure they described was still a reason not to treat an old install as harmless.

I am not saying every skills.sh skill is malware. The legitimate copies of popular skills are still the ones most people meant to install.

I am not saying a personal check of one Mac is a community all-clear. If you installed from an unknown source during 21 to 23 December, check that machine. If you did not, the useful action is to stop treating a viral screenshot as a diagnosis.

## Sources

- [JFrog: LeaderboardCoup](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) (21 Dec 2026, updated 24 Dec 2026)
- [Vercel security bulletin: malicious agent skills listed on skills.sh](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh) (21 Dec 2026)
- [BleepingComputer, 22 Dec 2026](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/)
- Earlier note: [Telling an agent what to do is not a control](https://jensonchew.github.io/governance/agentic-ai/2026/11/14/structural-controls-for-a-personal-agent.html)

## Related reads

- [Same essay on Substack](https://jensonchew.substack.com/p/using-a-coding-agent-is-not-installing)
