# A free job-application autopilot that stops before Submit

You commented **AUTO**. Here's the setup from the reel.

## Step 1. Connect Playwright

Free and open source, from Microsoft ([microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)). It lets Claude use a real browser. In your normal terminal, with Claude Code installed:

```
claude mcp add playwright npx @playwright/mcp@latest
```

## Step 2. Give Claude your resume and this prompt

> I'm a new grad looking for software jobs. Using the browser, search company career pages (not LinkedIn) for roles posted in the last 7 days. Match each one to my resume and put the top 10 in a table: company, role, link, match % and why. Then for each of the top 10, open the application, fill name, graduation date and resume, and write a new "why this company" answer specific to them. Stop before submitting. I will check and press Submit myself.

Change the first line to your own: level, field and timeframe.

## Keep it safe

Company sites only, about 10 a day. LinkedIn bans automation. You check every form and press Submit yourself.
