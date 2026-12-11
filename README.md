## Silas Apostol

I build iOS apps and tools for Claude Code. My app Strut has been on the App Store since June 2026,
with an Apple Watch app. I'm a CS student at UNC Charlotte (graduating May 2028), looking for a
Summer 2027 software engineering internship.

How I work: I design the product, direct Claude Code through the build, and debug it on my own phone
until it's right.

### Strut · [App Store](https://apps.apple.com/us/app/strut-steps-earn-screen-time/id6761438303)

Steps earn screen time. The apps you pick stay blocked until you're on pace for your step goal.

The parts I'm proudest of:
- **Step check-in at the block screen.** iOS doesn't promise background updates for step counts,
  so opening a blocked app asks for a fresh count and lets you in if you're on pace.
- **A pace curve that fits your day.** An even, all-day pace fails anyone with a job or classes,
  so onboarding asks about your routine and builds the curve around it.
- **Friends, leaderboards and challenges**, kept free.

Swift, SwiftUI, Apple Health, Screen Time API, StoreKit, Firebase. The source is private;
the hardest problems are written up [here](https://silasapostol13-web.github.io/).

### Buildreel · web app in progress

Makes marketing posts for the app you're building with Claude Code or Codex. While you build, your AI
sends it a screenshot and one line about what changed (never your code or chats). Nothing posts until
you approve it. It started as an iPhone app; I stopped that beta in December 2026 and I'm rebuilding
it as a web app. Not public yet.

Supabase, Cloudflare, and a connector Claude Code talks to over MCP.

### Side projects

- **[reel-inbox](https://github.com/silasapostol13-web/reel-inbox)**: a Claude Code tool (an MCP server)
  anyone can install. Share a Reel from your iPhone with a note; your Mac transcribes it locally, and
  Claude Code can read all of it later.
- **[fortnite-chest-route](https://github.com/silasapostol13-web/fortnite-chest-route)**: picks the best
  landing spot and the chest route that opens the most chests before the storm, built on the graph and
  Dijkstra code from my Data Structures class (worked through with AI as a tutor, which also gave me
  reference code for Dijkstra). Claude Code and Codex wrote the rest while I directed
  it and tested it in real matches. While I play over PS Remote Play, it reads the minimap off
  that window and draws an arrow to the next chest ([video](https://youtube.com/shorts/biYvF3ikXlw)).
- **[strut-dl](https://github.com/silasapostol13-web/strut-dl)**: Instagram's in-app browser was blocking
  App Store links from my bio. Six rounds of tests on my phone to find the one way out.

[LinkedIn](https://www.linkedin.com/in/silas-apostol-b377b7293/) · silasapostol13@gmail.com
