# Assignment 5 — AI-Assisted Sprint Health Report via Jira MCP

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will connect Claude Code to your Jira board through an MCP server, the same way you connected it to GitHub in Week 2, and build a read-only `/sprint-health` skill. The skill reads your current sprint through Jira's API and reports sprint velocity, stories at risk of missing the sprint, and items missing an estimate — but it must never create, edit, comment on, or transition a single ticket itself. You will prove that boundary holds by making a real change on the board yourself and confirming the skill only ever reports, never acts.

---

# Task 1 — Create a Jira API Token

## Goal

Generate an API token from your Atlassian account that the MCP server will use to authenticate with your Jira site. Do not screenshot the token value itself.

### Evidence

#### Screenshot 1 — Jira API token creation confirmation page showing the token name, with the token value not visible

<img width="1915" height="783" alt="image" src="https://github.com/user-attachments/assets/555ee17c-b0b2-4274-956e-dae3aa4b78d3" />


### Notes You Must Write (Very Important):

Why does the MCP server need your site URL and account email in addition to the token?

The Jira site URL tells the MCP server which Jira instance to connect to. The account email identifies the Atlassian user, while the API token authenticates that user's identity. All three details are required to establish an authenticated connection between the MCP server and Jira.

# Task 2 — Create .mcp.json at the Project Root

## Goal

Create or update `.mcp.json` at your project root with a Jira MCP server block, following the same shape as the GitHub MCP server you configured in Week 2.

### Evidence

#### Screenshot 2 — `.mcp.json` open in VS Code showing the Jira server configuration

<img width="1442" height="636" alt="image" src="https://github.com/user-attachments/assets/2604bc98-619e-4704-92e0-99f12f88348a" />


### Notes You Must Write (Very Important):

Compare this jira block to the github block from Week 2 Assignment 5. The GitHub server ran via npx (a Node.js package); this one runs via uvx (a Python package) — what stays exactly the same shape despite that difference, and why doesn't Claude Code care which language a given MCP server is written in?

Both GitHub and Jira MCP servers follow the same JSON configuration structure, even though they use different runtimes.

The following elements remain the same:

mcpServers: Holds the registered MCP server configurations.

Server name: Identifies each server, such as github or jira.

command: Specifies the command used to launch the MCP server.

args: Specifies the package and arguments required to run the server.

env: Stores environment variables and authentication credentials.

The main difference is that GitHub uses npx to run a Node.js package, whereas Jira uses uvx to run a Python package.

Claude Code does not care which programming language an MCP server is written in because both servers communicate using the Model Context Protocol (MCP). MCP provides a standard communication interface that allows Claude Code to connect with different tools and services regardless of their underlying programming language.

# Task 3 — Add Your Credentials to settings.local.json

## Goal

Add your Jira site URL, account email, and API token to `.claude/settings.local.json`, and confirm that file is listed in `.gitignore` so it is never committed.

### Evidence

#### Screenshot 3 — `settings.local.json` open in VS Code showing the `env` section, with the actual token value blurred or covered

<img width="1006" height="222" alt="image" src="https://github.com/user-attachments/assets/f733e61d-6a49-428a-a536-f74f88f1b29b" />


### Notes You Must Write (Very Important):

Why must JIRA_API_TOKEN live in settings.local.json and never in .mcp.json?

The JIRA_API_TOKEN is a sensitive authentication credential. It must be stored in .claude/settings.local.json because this file contains local configuration and is excluded from Git version control through .gitignore.

The .mcp.json file contains the MCP server configuration and may be shared or committed to a repository. Storing the actual API token there could expose sensitive credentials to other people.

Therefore, keeping the token in settings.local.json and referencing it through environment variables in .mcp.json improves security and prevents accidental exposure of credentials.

# Task 4 — Verify the Connection with /mcp

## Goal

Restart Claude Code and confirm the Jira MCP server shows as connected.

### Evidence

#### Screenshot 4 — `/mcp` output showing `jira: connected`

<img width="1263" height="676" alt="image" src="https://github.com/user-attachments/assets/bc2dab2f-b12d-40b1-a170-e6998d05f9b1" />


# Task 5 — Run a Live Query to Prove Real Board Data

## Goal

Ask Claude to list the issues in your current active sprint through the Jira MCP connection, and confirm the result matches what you see on your live board in the browser.

### Evidence

#### Screenshot 5 — Claude's response showing the live sprint issue list retrieved via Jira MCP

<img width="877" height="627" alt="image" src="https://github.com/user-attachments/assets/36390bb1-a96a-4f3a-9748-f41f5a21ca0d" />


### Notes You Must Write (Very Important):

How did you confirm this was real board data and not something Claude guessed?

I confirmed it was real board data by checking the Jira MCP tool execution results. Claude searched for the project "DevOps Micro-Internship Website – Amrutha", identified the project key as DMIWA, retrieved the Agile board, and fetched issues from the active Sprint 1 (Sprint ID: 35) using the Get Sprint Issues tool.

The issue keys, summaries, statuses, assignees, story points, and priorities were returned by Jira MCP. I used those live results to prepare the sprint summary instead of asking Claude to generate or assume issue details.

# Task 6 — Build the /sprint-health Skill

## Goal

Create a `/sprint-health` skill restricted to read-only Jira tools plus `Read`, with no issue-mutating tools and no `Write`. Run it and confirm it produces a report covering sprint velocity, at-risk stories, and items missing an estimate.

### Evidence

#### Screenshot 6 — `SKILL.md` frontmatter showing `allowed-tools` limited to read-only Jira tools plus `Read`, with `disable-model-invocation: true`

<img width="1485" height="446" alt="image" src="https://github.com/user-attachments/assets/4e25aa7d-883a-47f6-bcc0-a16dd7c39685" />


#### Screenshot 7 — `/sprint-health` output showing the full triage report against your real sprint

<img width="1311" height="655" alt="image" src="https://github.com/user-attachments/assets/b4c252b3-4a82-418d-abdc-524757435353" />


### Notes You Must Write (Very Important):

1. Which Jira MCP tools does this skill's allowed-tools list include, and which mutating tools (create issue, update issue, transition issue, add comment) does it deliberately exclude?

The skill's allowed-tools list includes:

mcp__jira__jira_search

mcp__jira__jira_get_issue

mcp__jira__jira_get_sprint

mcp__jira__jira_get_board

Read

These tools allow the skill to search Jira issues, retrieve issue details, view sprint information, inspect boards, and read files.

It deliberately excludes mutating tools such as:

Create Issue

Update Issue

Transition Issue

Add Comment

This ensures the skill can analyze Jira data without making changes to tickets or the board.

2. Why does a Scrum Master need this restriction more than almost any other role in this course?

A Scrum Master needs this restriction because their responsibility is to monitor sprint progress, identify blockers, track team performance, and help the team stay on schedule.

The sprint-health skill should provide accurate reports without changing issue statuses, estimates, assignments, or comments. Read-only access protects the Jira board as the team's source of truth and prevents accidental changes from affecting sprint tracking and reporting.

# Task 7 — Prove the Skill Never Mutates the Board

## Goal

Manually update one ticket on your board in the browser (for example, move a story to "Done" or add a missing estimate), then run `/sprint-health` again and confirm the new report reflects your change — proving the skill only ever reads live state and never wrote to the board itself.

### Evidence

#### Screenshot 8 — Second `/sprint-health` run showing the report now reflects your manual board change

<img width="702" height="557" alt="image" src="https://github.com/user-attachments/assets/2d9002d3-2650-43ef-acfa-480e8ddbb930" />


### Notes You Must Write (Very Important):

Map this assignment to Gather → Analyze → Human Act → Verify from Week 3 Assignment 6. Which step did you perform manually in the browser, and why must that step stay human?

Gather: The AI retrieved live sprint information from Jira using read-only MCP tools, including issues, statuses, story points, and sprint dates.

Analyze: The AI analyzed the sprint data to calculate velocity, identify at-risk stories, and find missing estimates or acceptance criteria.

Human Act: I manually changed the status of an issue on the Jira board through the browser. In my test, DMIWA-2 changed from To Do to Done.

Verify: I ran the sprint-health analysis again. The updated report detected the status change and recalculated sprint velocity from 0% to 40%.

The Human Act step must stay human because the Scrum Master is accountable for the Jira board and sprint decisions. The AI should provide information and recommendations, but a human must decide whether an issue should be moved, updated, or completed. This prevents accidental changes and maintains human accountability and control.

# Submission Instructions

Complete all tasks in sequence.

Your submission must include:
- All 8 required screenshots
- All the required notes

---

# Completion Checklist

- [ ] Task 1: Jira API token created, value never screenshotted (Screenshot 1)
- [ ] Task 2: `.mcp.json` has the Jira server block (Screenshot 2)
- [ ] Task 3: Credentials stored in `settings.local.json`, token blurred, file gitignored (Screenshot 3)
- [ ] Task 4: `/mcp` shows the Jira server connected (Screenshot 4)
- [ ] Task 5: Live query returned real sprint data, verified against the browser (Screenshot 5)
- [ ] Task 6: `/sprint-health` skill created with correct read-only `allowed-tools`, and produced a full report (Screenshots 6–7)
- [ ] Task 7: A manual board change was reflected in a second `/sprint-health` run (Screenshot 8)
- [ ] Skill never created, edited, transitioned, or commented on any issue
- [ ] Reflection answered (Notes)
- [ ] No API token value exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
