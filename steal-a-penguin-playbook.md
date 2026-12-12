# Steal a Penguin game design playbook

Dec 10, 2026 · @Jerry Ayala

Steal a Penguin already has the hard parts: a proven "steal it" idea, a working base-and-parade loop, rebirths, leaderboards and cheap Robux prices. What it lacks is what the top developers say brings players back. That means a guided first five minutes, offline earnings, daily and timed reasons to return, sound and effects on every action, and a few cheap repeat purchases. This playbook sums up 20 popular Roblox design videos and turns them into a ranked to-do list for the game.

## How this was made

The most popular GitHub tool for studying YouTube videos is [jdepoix/youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api), with about 8.1k stars ([star-history](https://www.star-history.com/jdepoix/youtube-transcript-api)). It turns a video's captions into text that an AI can read. Claude used the same caption method, but read them through YouTube's own Show transcript panel, because its workspace can't reach YouTube.

The 20 videos came from YouTube searches on Roblox game design, player retention, core loops, UI, monetization and fun. Videos with high view counts and recent uploads won, plus three official Roblox videos. Each transcript was read and summarized in plain words. Then the game's scripts in Studio were checked against every lesson. The full list with links is at the end.

## The six biggest lessons

Almost every video came back to the same six ideas.

1. **The loop is the game.** Players repeat one action, get a reward, and get a reason to do it again. Every repeat must feel good, so every action needs a sound and a visual effect.
2. **Players should be playing within seconds.** Show, don't tell. If a new player has to read a paragraph, most of them leave.
3. **Give people a reason to come back tomorrow.** Something should be waiting for them: offline earnings, a daily streak, a timed event, or a rare drop they could miss.
4. **Roblox recommends games that keep and pay.** The algorithm looks at play time, retention and fair monetization. Ads only buy the first data, and small steady spend beats one big blast.
5. **Sell relief, not power.** The best sellers are cheap repeat products that remove a pain, like speed, auto-collect or double offline cash. Passes are for permanent perks. Have a cheap starter pack and something at every price.
6. **Update in a loop.** Watch real players, guess what will improve one number, ship it, check the number, then keep or undo it. Weekly updates keep momentum.

## Player retention

Retention is the share of new players who come back, and Roblox's own guide splits it into three checkpoints. Each one points to a different weak spot.

| Checkpoint | When it's low, the problem is usually | What fixes it |
| --- | --- | --- |
| Day 1 (came back the next day) | The first few minutes | A guided start that shows the core loop right away; track each tutorial step with Analytics > Funnels |
| Day 7 (came back a week later) | Progression and social pull | Clear next goals, things to flex, enough content, live events and admin events |
| Day 30 (still playing a month later) | No end game | A long-term goal with permanent rewards or status, and a loop that stays fun at high levels |

Other retention lessons from the videos:

- **Something can happen while you're away.** A rare drop, a donation, or a friend passing you on the leaderboard pulls players back better than daily rewards alone.
- **Show what's ahead.** Let new players glimpse the high-tier stuff early so they have something to aim for.
- **Live events work.** The Bee Swarm Simulator developer said appearing in his own game and running surprise events made players feel part of a community.
- **Watch players, not just comments.** For every player who gives feedback, hundreds say nothing. Follow players around in your game and watch videos of people playing it.
- **Ads only start the engine.** One developer spent about $300 in week one and dropped to zero players when the ads stopped. The game grew past 2,000 players only after weeks of steady updates aimed at retention, plus more small ads.

## Gameplay loops

A core loop is the action players repeat most, the reward for it, and the reason to do it again. Steal a Penguin's loop is buy, carry home, earn, collect and buy better. Stealing adds tension and rebirth is the long loop.

- **Break the loop into parts.** Roblox's guide names three: the minute-to-minute action, the most repeated action, and the engine that lets players progress.
- **Loops sit inside loops.** Each parade penguin, steal attempt and cash pickup is a small loop inside the big one, and each should feel good on its own.
- **Action, then rest.** After a tense moment (a steal, a big purchase) give players a calm beat to enjoy the win, then show the next goal.
- **Always one clear goal on screen.** As a player gets close to one goal, show the next one, like the next penguin to afford or the next rebirth.
- **Polish the loop before anything else.** Most play time is spent there, so it needs the smoothest UI, steady frame rate and no bugs.

_(Diagram: Steal a Penguin core loop, 5 steps and what to add to each. See the original doc: https://claude.ai/artifact/D3THbdjc4XpxDgEFDoE2Nk)_

The inner arrow is the loop players repeat every few minutes. The outer arrow is the rebirth loop, which restarts it with more income.

## UI design

Good Roblox UI tells players what to do without words, and every button has the same look. Many players are on phones, so test everything on a small screen first.

- **Guide with visuals, not text.** Use big buttons, arrows, a glowing path and sounds to show where to go next. A player should understand the game even if it were in another language.
- **Give buttons identity and depth.** Use a bright gradient with the lightest color on top, plus a darker copy underneath so it looks 3D. Add a thick dark outline and a bold rounded font such as Fredoka One, which the game already uses.
- **Build the shop like a store window.** Put the best item first and biggest. Each card gets a name, a short line, a big picture, and a green price button with the Robux icon.
- **Keep one style everywhere.** Roblox's Style Editor (UI tab) saves colors and fonts as tokens. Its themes can swap the whole UI for a winter or holiday event in one step.
- **Export images under 1,024 pixels** so Roblox doesn't shrink and blur them.

## Monetization

The top earners sell cheap repeat products that remove a pain the player already feels. They show those products at the moment the pain hits. Only a small share of players ever spend (one video put it under 2%), so spenders must be treated well and never misled.

- **Developer products beat game passes for most things.** A pass sells once; a product can sell every session. One idle tycoon made about $43,000, and its three best sellers were all products: Speed Boost, 5x Cash and Auto-collect.
- **Find the pain by watching.** Follow one player for five minutes. Where they slow down, get bored or get frustrated is your next product.
- **Always have a cheap starter pack.** A small bundle shown after the first few minutes is the easiest way to turn a player into a buyer.
- **Repeat offers at the right moment.** One game asks "Double your offline earnings for 19 Robux?" when players collect offline cash, and its share of buyers jumped. If a player can't afford something, open the cash shop.
- **Price tiers like small, medium and large fries.** Offer a starter, a mid and a big option, and label the big cash pack as the best value.
- **Keep a tiny, frequent purchase.** Examples are locking your base, a revive, a quick boost, or a harmless troll.
- **More ways to buy means more sales.** Use a shop button, a quick-buy button next to the cash counter, and product stands in the world where players walk past them often.
- **Passes are for permanent perks** like 2x money, VIP or an exclusive cosmetic.
- **Also sells well:** limited-time items and event crates, themed bundles, and gifting passes to friends. Replace weak products instead of adding more, and turn on regional pricing.

## What makes a game fun

A fun Roblox game can be explained in one sentence, and it feeds a few basic wants. Those wants are growing, showing off, not missing out, getting good at something, and playing with friends.

- **One-sentence idea.** If a stranger can't get your game from its name and thumbnail in a moment, it struggles. "Buy or steal penguins off the parade" passes this test.
- **Five player drives:** progression (every action moves you forward), status (rare things to flex), fear of missing out (timed and limited things), mastery (tricks you can learn), and community (trading, teams, stealing from each other).
- **Universal fun:** make people laugh, feel powerful, compete and express themselves. The game should work for a 6-year-old and an adult.
- **Same game, new twist.** Top games in your genre share building blocks: the fantasy (the main verb), one unique mechanic, the loop "leave base, get thing, bring it home", a rarity roll, a lane-shaped map, the tension (PvP, PvE or both), and progression and collection. Tizzy RBLX says changing about 20% of these, mainly the fantasy and the unique mechanic, is enough for a 1,000 to 10,000 player game.
- **Genre ideas worth borrowing:** Steal an Egg restocks its eggs every five minutes, which creates urgency. Kick a Lucky Block adds a timing skill check, and many games add mutations (gold or rainbow versions) to stretch the collection.
- **Make something you love playing.** The developers on Roblox's RDC panel stressed keeping it fun and avoiding burnout.

## Steal a Penguin scorecard

The game is strong on its idea, its loop and its pricing. It is weakest on onboarding, return reasons and feedback effects. This check is based on the game's scripts in Studio on December 10, 2026.

| Area | What the game has now | What's missing |
| --- | --- | --- |
| Idea and tension | One-sentence idea, parade buying, stealing, base locks, fish slapping (PvP) | Nothing major |
| Core loop and progression | Buy, walk home, earn, collect, buy better; rebirths at $1M x3 each for +0.5x income | A clear "next goal" on screen |
| Onboarding (Day 1) | One line of tip text for 25 seconds that says "Hold E", which phone players don't have | A guided first five minutes with arrows; tracked tutorial steps |
| Reasons to return (Day 7) | Server-wide shout when someone gets or steals an ultra | Offline earnings, daily streak, timed or luck events, restock moments |
| End game (Day 30) | 5 ultra-rares with owner titles and effects; global, friends and richest leaderboards | A collection book (Index), badges, a reachable top goal |
| Ultra-rare odds | About 1,636 parade penguins per hour per server | At those odds one server sees a Prism about every 31 hours, a Seraph every 13 days and an Omega about every 7 years |
| Juice (sound and effects) | Slap sounds, comic pops, ultra-rare effects, a music playlist | Sounds and effects for buying, collecting cash, stealing, getting robbed, locking and rebirthing |
| Monetization | 4 cheap passes, 4 cash packs, Speed Boost, Robux penguins, a shop stall | Starter pack, auto-collect, double-offline offer, instant lock, gifting, "best value" label, shop opening when cash is short |
| Social | Friends leaderboard, stealing from others | Invite-a-friend prompt, friend bonus, group reward |
| Measuring | Nothing logged | Analytics funnels and custom events to see where players quit |

## The plan

Start with five quick wins this week: sounds and effects, a guided start, offline earnings, a starter pack and smarter shop prompts. Each one targets the weakest number in the scorecard. Ship one or two per update so you can tell which one helped.

### This week: quick wins

| # | Change | How it works in Steal a Penguin | Number it moves | Size |
| --- | --- | --- | --- | --- |
| 1 | Sounds and effects on every action | Coin sound and a floating cash number when collecting, a pop on buying, a cheer on a steal, an alarm when your base is being robbed, a click on lock, a celebration on rebirth, a siren when an ultra spawns | Play time | Small |
| 2 | Guided first five minutes | A glowing arrow leads: buy your first penguin, walk home, collect on the green pad, buy a better one, try a steal. Phone-friendly words, and each step logged as an analytics funnel | Day 1 | Medium |
| 3 | Offline earnings | Penguins keep earning at part speed while you're away, capped at several hours. On return a popup shows what they made, with a "Double it for 19 Robux" button | Day 1, Day 7, buyers | Medium |
| 4 | Starter pack | A one-time cheap bundle (a Legendary penguin, cash and a Speed Boost) offered after about five minutes of play | Share of buyers | Small |
| 5 | Smarter shop prompts | "Not enough cash" opens the cash shop, the Vault of Cash gets a "BEST VALUE" tag, and a "+" button sits next to the cash counter | Revenue | Small |

### Next one to two weeks

| # | Change | How it works in Steal a Penguin | Number it moves | Size |
| --- | --- | --- | --- | --- |
| 6 | Daily reward streak | A 7-day calendar where day 7 gives a Legendary penguin or a luck boost. Missing a day only restarts the streak | Day 7 | Medium |
| 7 | Penguin Index and badges | A book of all 17 penguins, shown as silhouettes until found, with bonus income for finishing a rarity row. Badges for first steal, first rebirth and first ultra | Day 30, status | Medium |
| 8 | Penguin Storm luck events | Every 30 to 60 minutes, 5 minutes of boosted ultra odds with a countdown for the whole server. You can also start one live while you stream on TikTok | Play time, Day 7 | Medium |
| 9 | Instant Lock | A tiny product that re-locks your base while the lock is cooling down, offered when someone is stealing from you | Share of buyers | Small |
| 10 | Auto-collect | A timed product that collects cash from your pads for you | Revenue | Small |
| 11 | Gifting | Buy a pass for a friend in the same server | Revenue, social | Medium |
| 12 | Rebalance the ultras | Keep them rare but seen: a Prism should show up within hours on a busy server, with the rarest reachable during storms. Check the Omega's 1 trillion cash price against what top players earn | Status, Day 30 | Small |

### Later

| # | Change | How it works in Steal a Penguin | Number it moves | Size |
| --- | --- | --- | --- | --- |
| 13 | Mutations | Gold, Diamond and Rainbow versions of every penguin with income multipliers | Day 30, collection | Large |
| 14 | Winter event | Limited holiday penguins, a winter UI theme, and an event countdown with a sign-up prompt | Day 7, buzz | Large |
| 15 | Friends and groups | An invite-a-friend prompt, an income bonus for each friend in the server, and a reward for joining your group | New players | Medium |

## How to run every update

Treat each update as a test of one guess about one number. That way you know what worked and can undo what didn't.

1. **Pick the weakest number** in your Creator Hub analytics: average play time, Day 1, Day 7, share of buyers, or revenue per buyer.
2. **Gather three kinds of evidence:** watch players live in your game and on stream, read your Discord and TikTok comments, and check what the top games in the genre do.
3. **Write the guess as one sentence:** "If I add offline earnings, Day 1 retention will go up."
4. **Ship one or two changes,** not ten, so the result is clear.
5. **Check the number after a few days.** Keep the change if it helped. Undo it if it hurt play time or retention.
6. **Repeat weekly.** The developers in these videos grew their games with daily or weekly updates.

For ads, spend small and steady over two to four weeks so Roblox gets enough data to start recommending the game. Fix retention before spending more.

## Keeping it fair for a young audience

Some videos push hard fear-of-missing-out tricks. With mostly young players, keep the urgency fun and never punishing, and follow Roblox's rules on paid luck.

- **Reward, don't punish.** A streak bonus is fine. Taking away progress for missing a day, or "you'll lose this" pop-ups, is not.
- **Prompt purchases rarely and at natural moments,** like collecting offline cash or being short of cash. Never pop the same offer again and again.
- **Paid luck must show its odds.** Roblox counts luck boosts as paid random items. Its [paid random items policy](https://create.roblox.com/docs/production/monetization/paid-random-items) says the odds must be shown before purchase. Free Penguin Storm events don't need this. A Robux luck boost would, plus a check of PolicyService's ArePaidRandomItemsRestricted for players in places that ban them.
- **Keep what the game does well:** every current Robux item gives exactly what it says, and parade penguins are seen before they're bought.

## The 20 videos studied

View counts are as of December 10, 2026.

| # | Video | Creator | Views | Topic |
| --- | --- | --- | --- | --- |
| 1 | [How To Make A Popular Roblox Game](https://www.youtube.com/watch?v=Le4QhC3dDGk) | AlvinBlox | 538K | Game design |
| 2 | [Here's Why Roblox Games Blow Up](https://www.youtube.com/watch?v=Y93DRfB-Deo) | AlvinBlox | 305K | Game design, retention |
| 3 | [Watch this before making ROBLOX Games](https://www.youtube.com/watch?v=xnlaYLnCtFc) | waveshine | 591K | Developer mindset |
| 4 | [DON'T Make a Roblox Game Without Watching This First](https://www.youtube.com/watch?v=vemqKJ-5yRE) | SmartyRBX | 871K | Planning |
| 5 | [Before You Make Your Roblox Game, Study THIS First](https://www.youtube.com/watch?v=N2FND74tgGE) | SmartyRBX | 105K | Player psychology |
| 6 | [Making A Viral Roblox Game Is Easier Than You Think](https://www.youtube.com/watch?v=kg_h09_x7no) | bubDEV | 95K | Viral stats |
| 7 | [Roblox Game Design Explained Like You're 5](https://www.youtube.com/watch?v=CRCcsYEB_6A) | Tizzy RBLX | 80K | Steal-genre design |
| 8 | [How I made a FRONT PAGE game in 30 Days](https://www.youtube.com/watch?v=4-ge-E9WvM4) | Zyonic | 213K | Launch and growth |
| 9 | [What are retention metrics on Roblox?](https://www.youtube.com/watch?v=LpAU6TheAZ4) | Roblox Creators | 37K | Retention |
| 10 | [The Retention Playbook (RDC 2025)](https://www.youtube.com/watch?v=YgyfcMfxQcI) | Roblox | 8K | Retention, live ops |
| 11 | [How to Improve Your Roblox Game Stats FAST](https://www.youtube.com/watch?v=HFcegpPPvpI) | Tizzy RBLX | 46K | Stats, monetization |
| 12 | [Making a Viral Roblox Tycoon in 14 Days](https://www.youtube.com/watch?v=JYvGdKRzwEo) | janisjanis01 | 387K | Tycoon design |
| 13 | [What's a core loop on Roblox?](https://www.youtube.com/watch?v=gkFKF9A-snY) | Roblox Creators | 40K | Gameplay loops |
| 14 | [How To Design a Gameplay Loop](https://www.youtube.com/watch?v=wTbSrOexWZU) | Apox Fox | 60K | Gameplay loops |
| 15 | [Core Game Loops](https://www.youtube.com/watch?v=aDE69s3pp7M) | Timothy Cain | 90K | Gameplay loops |
| 16 | [Make Your Roblox UI Look 10x Better](https://www.youtube.com/watch?v=F6AtQKo3uIY) | Develuper | 195K | UI design |
| 17 | [How to style your UI on Roblox](https://www.youtube.com/watch?v=_k1ea0OIKaU) | Roblox Creators | 178K | UI design |
| 18 | [My Roblox Game Made $43,292](https://www.youtube.com/watch?v=-PoyiiGhoNo) | MoseyTube77 | 44K | Monetization |
| 19 | [How to Monetize Your Roblox Game](https://www.youtube.com/watch?v=EhshrLa__h4) | Zyonic | 25K | Monetization |
| 20 | [The Secret To Making Your Roblox Game FUN!](https://www.youtube.com/watch?v=gc7K98RlOik) | SmartyRBX | 61K | Fun, core loop |

Tools: [jdepoix/youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) · [Roblox paid random items policy](https://create.roblox.com/docs/production/monetization/paid-random-items)
