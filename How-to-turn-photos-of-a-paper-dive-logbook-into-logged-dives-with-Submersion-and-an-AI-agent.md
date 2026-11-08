Lots of divers have years of dives sitting in a paper logbook and never get round to typing them in. So the desktop app can now let an AI agent (Claude Code, Claude Desktop or any other MCP client) read and update your logbook, with you approving every change.

Here's what that looks like with three (random, not mine) real logbook pages, in three different printed formats: Cozumel in 2024, O'ahu in 2006 and Santa Cruz Island in 2019.

<img width="415" height="739" alt="Pasted 2026-11-07 at 10 46 16 AM" src="https://github.com/user-attachments/assets/cc1f722a-ca56-4e49-919f-f7f12b9ec824" />
<img width="816" height="1024" alt="Pasted 2026-11-07 at 10 48 00 AM" src="https://github.com/user-attachments/assets/ba1ecdf0-9c98-49da-8aff-e60c4f4f6414" />
<img width="768" height="1024" alt="Pasted 2026-11-07 at 10 53 15 AM" src="https://github.com/user-attachments/assets/e874ca0a-a8ad-45aa-984b-08f8e19ab5c2" />

\
**1. Turn it on.** **Settings > Data > Advanced > Data tools > Agent access.** It only listens on your own computer and needs a token. The **Connect a client** section gives you a ready-made setup line for your agent.
<img width="1600" height="1350" alt="mcp-01-agent-access-settings" src="https://github.com/user-attachments/assets/8bbb6468-02c8-4961-9b21-7042305962f8" />

\
**2. Ask.** I saved the photos in a folder and asked Claude Code to add each dive with everything it could read: date, site, times, depths, tank pressures, temperatures, weight, suit, conditions and my comments. It cropped and zoomed into the hard-to-read handwriting by itself.

<img width="1600" height="758" alt="mcp-02a-claude-code-start" src="https://github.com/user-attachments/assets/4c1af4e2-e181-4ba7-beaf-046cfe038a9f" />

\
**3. Approve.** Nothing is written until you say so. Submersion shows exactly what will be added, field by field and in your units, and you choose **Allow** or **Deny**.

<img width="800" height="520" alt="mcp-03-allow-dialog" src="https://github.com/user-attachments/assets/ea1fa2fd-e475-46d4-849f-eda6d05353ee" />

\
**4. Review.** It told me what it guessed, and it put each guess in that dive's notes. For example, the 2019 page has no time written, none of the pages say whether the pressures are psi or bar, and it wasn't sure whether "Lawson's" was the right reading for my undergarment.

<img width="1600" height="1221" alt="mcp-04-claude-code-summary" src="https://github.com/user-attachments/assets/4a8d54b6-3bf6-4ff8-8fe1-a6b40811ec4a" />

\
The dives land with my own dive numbers (20, 66 and 46), the times off the page, and the conversions done: the Cozumel page's 3000 psi start pressure shows as 207 bar in my metric logbook.

<img width="800" height="631" alt="mcp-05-imported-dive-detail" src="https://github.com/user-attachments/assets/2fdf8516-97dc-4b8f-ba10-316d1a34a43c" />

\
**5. Undo if needed.** Every change lands in **Settings > Data > Change log**, marked **Agent**, and can be reverted.

<img width="1600" height="450" alt="mcp-06-change-log" src="https://github.com/user-attachments/assets/5b3f3514-1efb-46f1-8117-61b5747217d8" />

\
**Privacy:** Submersion's server only listens on your computer, but the agent you connect is a cloud AI service. The photos you give it, and whatever it reads from your logbook, go to that provider. Agent access is off by default, and it's desktop only (macOS, Windows, Linux).

The setup guide is under Agent access in the user guide at https://submersion.app/guide/