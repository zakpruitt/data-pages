---
name: wcl-raid-review
description: Analyze a Warcraft Logs report (warcraftlogs.com/reports/<code>) for Zak's guild Sanity Capped and turn it into a raid-night review data page with a personal section for Zak's character Bigchomper. Use when Zak shares a Warcraft Logs link, asks how the raid or a player did, what caused wipes, what to improve, or wants a log review, raid recap or parse comparison.
---

# Warcraft Logs raid review

Zak plays **Bigchomper** (Devastation Evoker) in **Sanity Capped**, Illidan (US), a Mythic progression guild.
A review is a page in this repo that shows how the raid did, what ended pulls, how each player did, and
a **personal Bigchomper section**: his best and worst pulls and what to do better. Include that section
whenever Bigchomper is in the log, even if Zak doesn't ask. Talk to him as "you" in chat. On the page,
call him "Bigchomper", since other raiders will read it.

Past reviews (copy their structure and design, and compare against them):
- `venomous-abyss-oct1-raid/`: Sszorak kill and 23 Twin Fangs pulls.
- `venomous-abyss-oct7-raid/`: Nymrissa kill and 32 Twin Fangs pulls, plus the first Bigchomper section.
  This is the current template.

## 1. Pull the data (Claude in Chrome)

The public report pages work without logging in. You don't need an API key; don't go looking for one.

1. Load the Chrome tools in one ToolSearch call. Include `javascript_tool`, `navigate`, `computer`,
   `tabs_context_mcp` and `tabs_close_mcp`. Open the report URL in a new tab.
2. Read `wcl.js` (next to this file) and pass its **entire contents** as the `text` of one `javascript_tool`
   call. That defines `window.WCL`. It is wiped whenever the tab navigates, so stay on the report page.
   If you do navigate (for example to find a new endpoint), paste the file again.
3. `await WCL.load('<code>')` returns every boss pull (`id:name:HP%|K:length`).
   `await WCL.loadAll()` then fills `WCL.data[fightId] = {deaths, dmg, heal}` for all boss pulls (about 10s).
4. Extra data as needed:
   - Per-player breakdowns: `WCL.byAbility(fight, 'damage-taken' | 'casts' | 'healing', playerId)`.
   - Cast timelines: `WCL.casts(fight, playerId)` returns `[[secondsIntoPull, ability], ...]`.
   - Use `WCL.pool(items, fn)` to loop over players × pulls.
   - Player ids come from `WCL.players`. Rows in the damage tables are **not sorted**, so sort them yourself.

### Getting data out (important)
- Tool results are cut off at about **1000 characters**. Results containing `=` or `&` can come back as
  `[BLOCKED: Cookie/query string data]`. So aggregate in the page with JS, and return compact strings that
  use `:` `|` `,` as separators. For bigger dumps, use `WCL.put(obj)`, then `WCL.page(0)`, `WCL.page(1)`, …
  until you see `END`.
- **Don't** try to send data to a localhost server, open a popup, or inject an iframe to get around this.
  The permission classifier blocks those (it did on Oct 7). Don't dig through other projects' transcripts
  or the `API Keys` folder either; that was blocked too. Chunked reads are fine: an Oct 7 review needed
  about 15 of them.
- Write the numbers you'll use into the page's data arrays as you go, so you don't have to fetch them again.

## 2. What to measure (keep it consistent week to week)

- **Wipe moment** = time of the pull's **10th death**. **Ended by** = the killing blow behind most deaths
  within ±4s of that moment. Check by hand when several mechanics land together, and use these categories:
  first, second or third Burst; Globule; Feast; Stone Breaker; opener wipe; or another named mechanic.
- **Early death** = more than 5s before the wipe moment. **First death** = the first death of the pull.
- **Average DPS/HPS** = total amount ÷ total seconds across the pulls the player was in, so longer pulls
  count for more. Get "was in" from `WCL.inFight(player, id)`, not from table rows. Healers use healing;
  everyone else uses damage.
- **Parses:** use the kill parse for kills. On wipes, show the average wipe parse and label it rough.
- **Progress vs last week:** best HP%, longest pull, pulls ended by each wall, pulls past each wall,
  death share by ability, and deaths per pull for new mechanics.
- **Report clock times:** a fight title like "Wipe 12 (40% at 10:26 PM)" gives one fight's local end time.
  Use it to anchor `start_time` offsets.

### Known quirks
- **Holy Priest** deaths barely log (probably Spirit of Redemption), so show "–" for their death counts.
- A battle res means a player can **die twice in one pull**. Count every death, not one per pull.
- **Duplicate names across characters:** on Oct 7, "Vilkas" was a Shadow Priest on Nymrissa and a Hunter
  later. Use the player id to keep them apart.
- Some players have no parse at all (Aarragorn on Oct 7). Show "–".
- Roster swaps happen mid-night (Bigchomper replaced Kedrilock at Twin Fangs pull 11). Say so on the page.
- Number pulls per boss (Twin Fangs pull 1..N, matching the "Wipe N" labels on Warcraft Logs), not by
  report fight id.

## 3. Bigchomper section

Pull these for each of his pulls:
- DPS and its rank among damage dealers, and the parse.
- Each death: time, killing blow, early or not, and death order in the pull.
- Defensive casts from `WCL.casts`: **Obsidian Scales** (12s, 2 charges), Renewing Blaze, Zephyr,
  Healthstone and potions.
- Damage taken by ability compared with the rest of the raid (from `byAbility` 'damage-taken'), to find
  avoidable damage where he takes the most.

The page should show:
- Tiles (average DPS and raid rank, pulls as top DPS, early and first deaths, defensive coverage of the
  big mechanic).
- A **per-pull timeline** with one row per pull: the boss Burst windows shaded, Scales casts as 12s bars,
  his death dots, a raid-wipe tick, and DPS · rank on the right.
- Best and worst pull cards.
- What killed him.
- A short ranked "What to aim for" list.

Oct 7 baseline to compare against:
- 358k average DPS, raid #1, top on 17 of 21 pulls.
- 5 early deaths; Visceral Burst killed him 7 times.
- Scales was active for the second Burst on only 4 of 18 pulls; Healthstone was used once in 22 pulls.
- Most Toxic Fumes taken in the raid.

Check whether these improved and say so plainly, good or bad.

## 4. Boss notes (add to this as we learn more)

**The Twin Fangs (Mythic, The Venomous Abyss)**, from logs plus Method, Mythic Trap and the Warcraft Wiki:
- **Visceral Burst** kills in waves at about **0:45–0:52**, **1:43–1:58** and **3:18–3:30**.
  The second wave was the main wall on both Oct 1 and Oct 7.
- **Caustic Globule:** players at max **Eternal Venom** stacks (9 or 10; the sources disagree) drop
  globules on death. Any crowd control removes their **Barbed Bulwark** shield. The deaths cluster at
  about 1:22.
- **Ravenous Feast:** a soak at about 2:00 that consumes Eternal Venom stacks. On Heroic it leaves a
  vulnerability debuff (one soak per set); this isn't confirmed for Mythic. It became the wall behind the
  second Burst on Oct 7, often after players were lost at the Burst.
- **Stone Breaker:** mass deaths at 3:00–4:00. The Wiki says the platform reverberates if it hits no
  player. It ended both of the best Oct 7 pulls.
- **Concentrated Spittle** on the tank at 0:05 caused both opener wipes on Oct 7.
- **Toxic Fumes:** constant damage, and avoidable to some degree (Bigchomper took the most).

**Nymrissa Wavecaller:** killed Oct 7 (pull 3, 6:47). Wipes came from Shatter (a mass death around 2:08)
and Frost Burst, Water Jet and Abyssal Rain around 0:55.

**Sszorak:** killed Oct 1 (pull 11). Wipes came from Venomous Surge, Virulence, and
Mutilate / Mutilated Gash.

**Hyjal Summit (Warcraft Logs Forever, zone 3002, 20-player)**, Dec 20 2026, `hyjal-summit-dec20-spuggies-review`:
- Killed Gharalis, Kathris, The Restoration of Ala'ro, Tracker Stillwind and Council of Thorns (pull 10).
  Nythus the Dreambound: 2 pulls, best 23.9%, Crushing Brambles was 20 of 41 deaths.
- Spuggies (Discipline) baseline: kill parses 62/55/94/72/63, 8.0 shields a minute against a top-100
  median of 18.8, 26% overheal against 15%, 12 to 20 damage and wand casts a kill against none.
- Top-100 rankings: `/zone/rankings/table/3002/hps/<boss>/3/20/1/<Class>/<Spec>/0/0/0/0/0/?page=1` gives
  100 rows a page. Other reports' tables, `summary`, `auras` and `resources-graph` (100 = mana) load from
  the same tab. The site returns HTTP 429 after roughly 350 quick requests: fetch one log at a time with
  a 2.5s pause. Results come back whole when returned as an array of strings under 1000 characters each.
- The Claude extension is in Chrome's "Profile 1": start Chrome with `--profile-directory="Profile 1"`.

**The Barrow Deeps (Warcraft Logs Forever, report zone 3052, rankings zone 3003, 10-player)**, Dec 21 2026,
`sonya-darkhallow-dec21-holy-priest-review`:
- Sonya Darkhallow (boss 3490): 9 wipes then a deathless kill in 5:08. Six wipes ended near 20% boss health
  at about 4:10 to 5:00 with Shadow Sphere killing blows.
- Spuggies swapped Discipline to Holy (20/31/0) for pulls 8 to 10. Holy baseline on the kill: 645 HPS, parse 78,
  Prayer of Mending every 11.5s (top 100: 13.2s), Renew 6.2 a minute (9.7), shields 2.3 a minute (4.5),
  no potion or rune (2 and 2), 22 wand shots, Holy Specialization 2/5. Top 100 Holy: rank 100 is 756 HPS, rank 1 is 979.
- Rankings table for a zone other than 3002 uses the rankings zone id, not the report's zoneID:
  `/zone/rankings/table/3003/hps/3490/3/10/1/Priest/Holy/0/0/0/0/0/?page=1`. Its HTML also holds every row's
  talent build (`selectedNodes`, ability ids). A per-player `summary` page (source id in the slot after the end
  time) embeds the blueprint that maps those ids to talent names, plus stats and gear.
- Cast events carry `ability.guid`, which gives the spell rank (Renew 9 is 10929, Renew 7 is 10927, and so on).
- Buffs: `/reports/auras/<code>/<fight>/<start>/<end>/buffs/0/<source>/0/0/0/source/0/-1.0.-1.-1/0/Any/Any/0`.
  The result mixed in other players' buffs, so do not compare consumables from it.
- `setTimeout` pauses are fine while the tab is visible; a single javascript_tool call times out after 45s,
  so run long loops in the background and poll.

**Hyjal Summit and Barrow Deeps full clear, Dec 22 2026**, `spuggies-dec22-top100-review` (report 8MDGmVng6b1jCkNT):
- Spuggies was top healer on all 21 pulls. Holy on Onyxia, Hyjal bosses 1 to 4 and Barrow Deeps; Discipline on Hyjal 5 to 10.
  Healing parses 39 to 98 (median 86.5), damage parses 95 to 99. Top 100 for healing on 2 of 18 kills (Tracker Stillwind
  rank 47, Ala'ro rank 85), top 100 for damage on 10 of 18.
- Raid-damage test: his HPS = raid healing per second x his share. Sample 10 top-100 logs per boss for raid total and the
  priest's share; "ceiling" = this raid's total x top share. Ceiling under rank 100 on 12 of 18 kills (raid-capped); on
  Gharalis, Kathris, Time-Lost Battalion and Chillhowl the healing was there. Raid healing was 80% of the top median.
- Baselines: 5.3 damage casts a minute (top 100: 0), Holy Renew 6 to 8 a minute in Hyjal (top 11 to 22), Discipline
  shields about 18 a minute (top 22 to 26), potions on 4 of 18 kills, no runes. Well of Sorrow is a Prayer of Healing
  fight (top 18 casts a minute); Kathris as Holy is a shield fight (top 10 a minute).
- About 650 requests at roughly 0.85 a second (0.9s pause after each) drew no 429. Report hash route in the user's link
  (`?view=rankings`) is fine to load helpers on. About 10% of top logs are German, Korean, Spanish or Russian: map spell
  names before taking medians. `Dark Sacrifice` is a separate cast from Dark and Demonic Rune, do not count it as a rune.
- 40-player Onyxia rankings zone id is still unknown.

Present mechanic notes from guides as "per Method" etc., and point out where sources disagree.
Link the guides in the page's method section.

## 5. Build and publish

- Start from the latest review's `index.html`. Reuse its CSS, the chart helpers (`el`, `tooltip`,
  `hover`, `bars`), and its section order: header tiles → short version → every pull → per-boss
  sections → player table → what to work on → Bigchomper → method → footer link to the previous week.
- Write the fragment in the scratchpad.
- Preview it by serving the repo with `python -I -m http.server <port> --bind 127.0.0.1` in the
  background and opening it in Chrome (Chrome won't open `file://` URLs).
- Check that every SVG chart and table rendered: count `svg`, `.bar-row` and table rows. A helper called
  without its fallback argument once stopped every chart below it from rendering.
- Before publishing, re-check every number in the prose against the data you pulled.
- Publish with the **publish-page** skill, using slug `<raid-slug>-<mon><day>-raid`
  (for example `venomous-abyss-oct7-raid`). Commit as `add <slug>` and push. No Co-Authored-By line.
- Close any Chrome tabs and stop any servers you started.
- Finally, add the night's key numbers to the baselines in this file (sections 3 and 4) and commit that too.
