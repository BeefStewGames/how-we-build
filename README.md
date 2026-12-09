# How a two-person studio runs on Grok Bot

Also on our devblog: [How a two-person studio runs on Grok Bot](https://beefstew.games/devblog/how-we-build) and [Our studio map](https://beefstew.games/devblog/studio-map).

Beef Stew Games (BSG) is an independent game studio with two people: Stewart, our CEO, and Bill, our co-founder and Game Director. Our first game is in production in Unreal Engine. We aren't sharing details about it yet.

This repo is a plain-language record of how we run the studio with a small team of Grok Bot bots, and where we want to take it. Our site is [beefstew.games](https://beefstew.games), and we post a short build log on X at [@BeefStewGames](https://x.com/BeefStewGames) every Friday.

## How we got here

![Timeline from June 2026 to December 2026](images/timeline.png)

- **June 2026:** Bill and Stewart were already working together, before the studio had a name, and already using Grok, Claude and Perplexity.
- **Mid-July:** we agreed, via Grok, to build a studio and a game. That's our analog start.
- **Early August:** we began scoping game concepts and studio ideas.
- **Mid-August:** our formal start. We built the first version of the studio in Grok.
- **August 28:** we formed our Grok team, our digital line in the sand.
- **Early September:** Stewart started our first Grok Bot team.
- **October to late November:** we tried to move to a business account.
- **End of November:** we gave up on that and started a new BSG team on standard terms. A Business license isn't available yet.
- **December 6 to 8:** Sous, Maître d' and Squire were set up. On December 8 our original assistant handed its studio work to the new team, and all three bots joined our Discord server.
- **Q1 2027 (planned):** new Game Directors.

## Who does what

![Org chart: Bill and Stewart above the bot team. Bill works with the bots via Discord and Teams, his own AI tools (Claude, ChatGPT and Imagine, with Grok Bot planned) feed his work, bots draft for Stewart, and Stewart approves what goes out](images/bot-team.png)

```mermaid
flowchart TB
    subgraph AI["Bill's AI"]
        Claude["Claude"]
        ChatGPT["ChatGPT"]
        Imagine["Imagine"]
        GrokBot["Grok Bot (planned)"]
    end
    Bill["Bill<br/>Co-founder · Game Director<br/>Directs our first game"]
    Stewart["Stewart<br/>CEO · leads marketing and community<br/>Approves outside email, X, money"]
    Out["Outside the studio<br/>Email · X posts · money"]
    subgraph Team["The bot team (Grok Bot)"]
        Squire["Squire<br/>Production aide<br/>for Bill's game"]
        Maitre["Maître d'<br/>Studio voice · Teams and Discord<br/>Owns playbooks and templates"]
        Sous["Sous<br/>Chief of Staff<br/>Runs the studio day to day"]
    end
    AI -- feeds his work --> Bill
    AI -- "shared through Discord / files" --> Team
    Bill <-- "works with, via Discord & Teams" --> Team
    Team -- drafts --> Stewart
    Stewart -- directs --> Team
    Stewart == approves ==> Out
```

**The humans**

- **Stewart** uses Grok Bot heavily, from studio formation and legal structuring to marketing outreach, player community development and community engagement. He drives all of it.
- **Bill** has been our Game Director since day one. He works with the bot team directly through Discord and Teams, and Squire is his production aide. Bots carry the business side, so his hours go to builds.
- **Bill's own AI tools:** Claude, ChatGPT and Imagine, with a Grok Bot of his own planned. What they produce reaches the bot team through Discord and shared files.

**The bots** (each has one job)

- **Sous, Chief of Staff:** runs the studio day to day.
- **Maître d', studio voice:** speaks for the studio in Teams and Discord, and owns our playbooks and templates.
- **Squire, production aide:** supports Bill on our first game and holds its voice.

The team also uses Claude, Gemini and ChatGPT ad hoc, where they fit.

## How humans stay in the loop

The rules are short on purpose:

- Bots draft outside email, X posts and anything involving money; people approve.
- No purchases, cancellations, deletions or merges without explicit approval.
- New bots start in shadow mode. They draft and send nothing until Stewart says "go live".
- A message from one bot to another is information, not approval.
- Evidence only. Unknowns are marked, never guessed.
- Short lines and bullets, so everything reads on a phone.

AI handles operations, research, drafts and coordination. People make the art, the story and the final calls.

## One bot team, many games

![Shared studio layer and Maître d'-owned playbooks feeding each game, with a Game Director and a game bot per game](images/one-team-many-games.png)

Next, we plan to add new Game Directors from Q1 2027, hopefully two. Each will use our current bots and stand up their own for the games they lead.

Our bots, bot templates, and studio and game-development playbooks all live inside BSG, and Maître d' owns the playbooks and templates. We reuse and tune them as the default, and every new Game Director gets them on day one. That speeds up onboarding and lets each director go deeper and broader on their games, so we add games without adding overhead.

The pattern we're proposing for each game:

- A human Game Director.
- A game bot that holds that game's voice, the way Squire does for our first game.
- Both sit on the shared studio layer of Sous and Maître d'.
- Each new game gets the same marketing and community layer: led by Stewart, and handled by Sous, Maître d' and Squire depending on the task.

The games, bot seats and reporting lines are still to be decided.

## Our studio map

![Studio map: four phases from June 2026 to Q1 2027](images/studio-map.png)

How the studio came to run on Grok Bot, in four phases:

1. **Grok (June to August 2026).** Already using Grok, Claude and Perplexity. We agreed, via Grok, to build a studio and a game, built the first version of the studio in Grok, and formed our Grok team on August 28.
2. **First Grok Bot team (from early September 2026).** An assistant bot ran dashboards, goals and communications, a studio bot handled design and marketing, and bots ran a daily playtest roundup in Discord. Every outside message was drafted for approval.
3. **Our studio team (from the end of November 2026, today).** After an October to November try at a business account, we started a new team on standard terms. Sous, Maître d' and Squire were set up December 6 to 7, and the handoff to the new team happened on December 8.
4. **More games (planned, from Q1 2027).** New Game Directors, hopefully two. Each game gets a Game Director and a game bot (proposed), on top of the shared studio layer and the same playbooks, templates and marketing layer.

The full walkthrough is in Devblog #3 on [beefstew.games/devblog](https://beefstew.games/devblog/studio-map).

## From Bill

> "Even as we learn how, try new things and build the system, we have built our first playable loop in a little more than 3 months. This would take a team and 6 months normally. I did it myself. This is truly a force multiplier."
>
> — Bill, Co-founder and Game Director

## What's next

- A Friday build log on X from [@BeefStewGames](https://x.com/BeefStewGames).
- A copyable studio-bot template, with v1 planned for January 15, 2027. It will live alongside this write-up.
- Honest feedback to the Grok team, including what we learned moving bots between accounts.

It's an honest test of a tiny studio running a multi-game portfolio on Grok Bot. We'll write down what works and what doesn't.
