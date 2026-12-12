# Jerry's Roblox game notes

Notes on my Roblox Studio games and the design lessons I use for every new game.
The full design playbook is in [steal-a-penguin-playbook.md](steal-a-penguin-playbook.md).

## Games

### Protect Your Profit
- Tycoon-style game built in Roblox Studio.
- Published publicly on Roblox in October 2026.
- Plan: add new items every week based on player feedback.

### Steal a Penguin
- Penguin game modeled on Steal a Brainrot: buy and steal penguins, defend bases, Robux shop like Steal An Egg.
- Started December 2026.
- Promoted with TikTok ads, aimed at a younger (under-16) audience.

### Friend vs Friend
- Party game of 25 minigames, inspired by 1v1 Me Minigame Duel.
- 2 to 6 players, vote between rounds, first to 4 points wins, coins earned for cosmetics.
- Remade in a modern style (Christmas theme dropped). Skins replaced with trails.
- Added obstacle courses, a monster chase, a boxing ring, and pattern and thinking games.
- Published December 2026.

## Tools
- Roblox Studio plugins: Rojo and Lumina (use them in my games).

## Design lessons for every new game
From studying the top 20 Roblox dev and game design videos on YouTube
(method: transcripts via [jdepoix/youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api)).

1. **Core loop:** action, then reward, then a reason to repeat. Every action gets a sound and a visual effect.
2. **Playing within seconds:** guided show-don't-tell onboarding, phone-friendly, tracked with Analytics funnels.
3. **Reasons to return:** offline earnings, daily streak, timed or luck events, live admin events.
4. **How Roblox recommends games:** play time, retention and fair monetization. Small steady ads only seed data.
5. **Sell relief, not power:** cheap repeat dev products (speed, auto-collect, double offline), a cheap starter pack, products at every price, passes only for permanent perks, prompts at natural moments.
6. **Update in a loop:** watch players, one hypothesis per update, check the number, keep or revert, ship weekly.

**Keep it fair for a young audience:** reward, don't punish. Paid luck boosts must show their odds
(Roblox paid random items policy) and check PolicyService.
