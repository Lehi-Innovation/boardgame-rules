---
title: Board Game Rules
layout: default
---

# Board Game Rules

AI-friendly rules summaries for board games — built for asking an AI assistant rules questions **in the middle of a game**, including by voice. Every game ships two artifacts: a structured summary and the full extracted rulebook text, so your assistant can fall back to the source when precision matters.

## How to Use

### With Claude (voice or text)

Start a conversation with Claude and paste this prompt:

```
You are a board game rules expert helping players mid-game.

The machine-readable game catalog is at:
https://lehi-innovation.github.io/boardgame-rules/games.json
When I mention a game, find it in the catalog (match on title or slug) and
fetch its summary_url.

Answering rules questions:
1. Answer from the summary when it clearly covers the question.
2. If the summary doesn't cover it, or the stakes are high (scoring, victory
   conditions, game end), fetch the game's rulebook_text_url — the full
   rulebook text — and search it. The rulebook text outranks the summary.
3. Every summary starts with a verification banner. If it says "Unverified"
   or "Known errors", double-check answers against the rulebook text first.
4. Say which source you used. If neither source settles it, say so plainly
   rather than guessing.
5. If I tell you an answer was wrong at the table, give me the "Report a
   rules error" link from that game's summary page so the database gets fixed.
```

Then just ask questions — "How does trading work in Catan?" or "What happens when you run out of cards in Arcs?"

**For voice:** Paste the prompt into a Claude conversation on the mobile app, then switch to voice mode. Claude will remember the instructions and you can ask rules questions hands-free at the table.

**Even better — MCP:** This repository ships an MCP server (`mcp_server/`) that gives Claude direct tools to look up games, search rulebook text, and report errors. See the [repository README](https://github.com/Lehi-Innovation/boardgame-rules) for setup.

### With ChatGPT, Gemini, or other assistants

The same prompt works — any AI assistant that can fetch web pages will pull the rules on demand.

### Status badges

| Badge | Meaning |
|-------|---------|
| ✅ | **Verified** — fact-checked against the rulebook text |
| ⚠️ | **Unverified** — AI-generated, not yet fact-checked (or no source text available) |
| ❗ | **Known errors** — an audit found inaccuracies; prefer the rulebook text linked on the page |

### Found a wrong rule?

Every game page has a **Report a rules error** link. Reports are verified against the original rulebook text and confirmed fixes are merged back — the database improves every time a table catches a mistake.

---

## Available Games


[#](#0-9) | [A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) | [H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) | [O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) | [V](#v) | [W](#w) | [Z](#z)

### 0-9 {#0-9}

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [10 Days in Europe](rules/10-days-in-europe/) | 2-4 | 20-30 min | Alan R. Moon, Aaron Weissblum | ✅ |
| [12 Thieves](rules/12-thieves/) | 2-4 | 45 min | Thorsten Gimmler | ⚠️ |
| [13 Days: The Cuban Missile Crisis](rules/13-days-the-cuban-missile-crisis/) | 2 | 45 min | Daniel Skjold Pedersen, Asger Sams Granerud | ✅ |
| [13 Dead End Drive](rules/13-dead-end-drive/) | 2-4 | 45 min | Unknown | ⚠️ |
| [1754: Conquest -- The French and Indian War](rules/1754-conquest-the-french-and-indian-war/) | 2-4 | 60-120 min | Beau Beckett, Jeph Stahl | ✅ |
| [1775: Rebellion](rules/1775-rebellion/) | 2-4 | 60-120 min | Beau Beckett, Jeph Stahl | ✅ |
| [1812: The Invasion of Canada](rules/1812-the-invasion-of-canada/) | 2-5 | 60-120 min | Beau Beckett, Jeph Stahl | ✅ |
| [1830: The Game of Railroads and Robber Barons](rules/1830-the-game-of-railroads-and-robber-barons/) | 2-7 | 180-360 min | Francis Tresham | ✅ |
| [1960: The Making of the President](rules/1960-the-making-of-the-president/) | 2 | 90-120 min | Christian Leonhard, Jason Matthews | ✅ |
| [1989: Dawn of Freedom](rules/1989-dawn-of-freedom/) | 2 | 150-180 min | Jason Matthews, Ted Torgerson | ✅ |
| [20 Questions](rules/20-questions/) | 2-4 | 30 min | Unknown | ✅ |
| [221B Baker Street: The Master Detective Game](rules/221b-baker-street-the-master-detective-game/) | 2-6 | 60-90 min | Jay Moriarty | ⚠️ |
| [3-6-9](rules/3-6-9/) | 3-5 | 45-60 min | Alex Raulli | ⚠️ |
| [30 Seconds](rules/30-seconds/) | 3-16 | 30 min | Calie Esterhuyse | ⚠️ |
| [5 Seconds Rule](rules/5-seconds-rule/) | 3+ | 30 min |  | ⚠️ |
| [51st State: Master Set](rules/51st-state-master-set/) | 1-4 | 40-90 min | Ignacy Trzewiczek | ✅ |
| [51st State: Ultimate Edition](rules/51st-state-ultimate-edition/) | 1-4 | 40-90 min | Ignacy Trzewiczek | ✅ |
| [6 nimmt! Junior](rules/6-nimmt-junior/) | 2-5 | 20 min | Wolfgang Kramer | ✅ |
| [7 Ages](rules/7-ages/) | 2-7 | 120-600 min | Harry Rowland | ✅ |
| [7 Wonders](rules/7-wonders/) | 3-7 | 30 min | Antoine Bauza | ✅ |
| [7 Wonders: Architects](rules/7-wonders-architects/) | 2-7 | 25 min | Antoine Bauza | ✅ |

### A

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [A Castle for All Seasons](rules/a-castle-for-all-seasons/) | 2-4 | 45-60 min | Inka Brand, Markus Brand | ✅ |
| [A Column of Fire](rules/a-column-of-fire/) | 2-4 | 60-90 min | Michael Rieneck | ✅ |
| [A Distant Plain](rules/a-distant-plain/) | 1-4 | 120-360 min | Brian Train, Volko Ruhnke | ✅ |
| [A Feast for Odin](rules/a-feast-for-odin/) | 1-4 | 30-120 min | Uwe Rosenberg | ❗ |
| [A Few Acres of Snow](rules/a-few-acres-of-snow/) | 2 | 60-120 min | Martin Wallace | ✅ |
| [A Game of Thrones: Catan - Brotherhood of the Watch](rules/a-game-of-thrones-catan-brotherhood-of-the-watch/) | 3-4 | 60-90 min | Klaus Teuber | ✅ |
| [A Game of Thrones: The Board Game](rules/a-game-of-thrones-the-board-game/) | 3-6 | 120-240 min | Christian T. Petersen | ✅ |
| [A Game of Thrones: The Card Game](rules/a-game-of-thrones-the-card-game/) | 2-4 | 60-120 min | Eric M. Lang, Nate French, Christian T. Petersen | ✅ |
| [A Game of Thrones: The Card Game (Second Edition)](rules/game-of-thrones-the-card-game/) | 2-6 | 60-120 min | Nate French, Eric M. Lang | ❗ |
| [A House Divided: War Between the States 1861-65](rules/a-house-divided-war-between-the-states-1861-65/) | 2 | 60-120 min | Frank Chadwick | ✅ |
| [A la Carte](rules/a-la-carte/) | 2-4 | 30-40 min | Karl-Heinz Schmiel | ✅ |
| [A Study in Emerald](rules/a-study-in-emerald/) | 2-5 | 60 min | Martin Wallace | ✅ |
| [A.D.E.L.E.](rules/a-d-e-l-e/) | 1-5 | 60-90 min | Albert Reyes | ✅ |
| [Abalone](rules/abalone/) | 2 | 30 min | Michel Lalet, Laurent Levi | ⚠️ |
| [Abande](rules/abande/) | 2 |  | Dieter Stein | ⚠️ |
| [ABBA Monopoly](rules/abba-monopoly/) | 2-8 | 60-180 min |  | ✅ |
| [Abilene](rules/abilene/) | 2-3 | 45-60 min | Roland Siegers | ⚠️ |
| [Ablaze!](rules/ablaze/) | 2-4 | 45-60 min | Heinrich Glumpler | ⚠️ |
| [About Time](rules/about-time/) | 2-4 | 45-60 min | Unknown | ❗ |
| [Abyss](rules/abyss/) | 2-4 | 30-60 min | Bruno Cathala, Charles Chevallier | ✅ |
| [Accasta](rules/accasta/) | 2 | 30-45 min | Dieter Stein | ✅ |
| [Ace of Aces](rules/ace-of-aces/) | 2 | 15-30 min | Alfred Leonardi | ⚠️ |
| [Ace of Aces: Wingleader](rules/ace-of-aces-wingleader/) | 2 | 15-30 min | Alfred Leonardi | ❗ |
| [ACHTUNG!](rules/achtung/) | 3-10 | 30-60 min | Unknown | ⚠️ |
| [Acquire](rules/acquire/) | 2-6 | 90 min | Sid Sackson | ✅ |
| [Acronymble](rules/acronymble/) | 3-8 | 30-60 min | Steven May | ❗ |
| [Across Suez: The Battle of the Chinese Farm](rules/across-suez-the-battle-of-the-chinese-farm/) | 2 | 60-120 min | Jim Dunnigan, Mark Herman | ⚠️ |
| [Activity](rules/activity/) | 3-16 | 60 min | Paul Catty, Ernst Führer | ⚠️ |
| [Ad Astra](rules/ad-astra/) | 3-5 | 60 min | Bruno Faidutti, Serge Laget | ✅ |
| [Adaptoid](rules/adaptoid/) | 2 | 20 min | Nestor Romeral Andres | ✅ |
| [Adji-boto](rules/adji-boto/) | 2 | 15-30 min | Traditional | ⚠️ |
| [Admirals](rules/admirals/) | 2-4 | 60-120 min | John Bohrer | ⚠️ |
| [Advance to Boardwalk](rules/advance-to-boardwalk/) | 2-4 | 45 min | Charles Phillips | ✅ |
| [Advanced Civilization](rules/advanced-civilization/) | 2-8 | 360-720 min | Francis Tresham | ✅ |
| [Advanced Squad Leader: Starter Kit #2](rules/advanced-squad-leader-starter-kit-2/) | 2 | 60-240 min | Ken Dunn | ⚠️ |
| [Advanced Squad Leader: Starter Kit #3](rules/advanced-squad-leader-starter-kit-3/) | 2 | 60-240 min | Ken Dunn | ⚠️ |
| [Advanced Third Reich](rules/advanced-third-reich/) | 2-6 | 180-600 min | Bruce Harper | ⚠️ |
| [Adventure Land](rules/adventure-land/) | 2-4 | 45 min | Wolfgang Kramer, Michael Kiesling | ✅ |
| [Adventurer](rules/adventurer/) | 2-6 | 60-120 min | Greg Costikyan | ⚠️ |
| [AeroTech](rules/aerotech/) | 2-6 | 120-240 min | FASA Corporation | ⚠️ |
| [Aether](rules/aether/) | 2 | 15-30 min | Unknown | ⚠️ |
| [Aether Captains](rules/aether-captains/) | 1 | 20-30 min | Todd Sanders | ⚠️ |
| ↳ [Aether Captains: Clockwork Cabal](rules/aether-captains-clockwork-cabal/) | 1 | 20 min | Todd Sanders | ⚠️ |
| [Affenstark](rules/affenstark/) | 2-4 | 15-20 min | Unknown | ⚠️ |
| [Aficionado](rules/aficionado/) | 3-8 | 30-45 min | Unknown | ⚠️ |
| [Afrika Korps](rules/afrika-korps/) | 2 | 120-240 min | Charles S. Roberts | ✅ |
| [Afrikan tähti](rules/afrikan-t-hti/) | 2-6 | 30-60 min | Kari Mannerla | ✅ |
| ↳ [Afrikan tähti: Retkikunnat](rules/afrikan-t-hti-retkikunnat/) | 2-4 | 45-60 min | Unknown | ⚠️ |
| [After the Holocaust](rules/after-the-holocaust/) | 2-6 | 180-360 min | Irad B. Hardy, Redmond A. Simonsen | ⚠️ |
| [Aftermath](rules/aftermath/) | 1-4 | 90 min | Jerry Hawthorne | ❗ |
| [Age of Discovery](rules/age-of-discovery/) | 2-4 | 45 min | Alfred Viktor Schulz | ⚠️ |
| [Age of Empires III: The Age of Discovery](rules/age-of-empires-iii-the-age-of-discovery/) | 2-5 | 120 min | Glenn Drover | ✅ |
| [Age of Industry](rules/age-of-industry/) | 2-5 | 90-120 min | Martin Wallace | ⚠️ |
| [Age of Mythology: The Boardgame](rules/age-of-mythology-the-boardgame/) | 2-4 | 120-180 min | Glenn Drover | ⚠️ |
| [Age of Napoleon](rules/age-of-napoleon/) | 2 | 180-360 min | Renaud Verlaque | ✅ |
| [Age of Renaissance](rules/age-of-renaissance/) | 3-6 | 120-360 min | Don Greenwood, Jared Scarborough | ✅ |
| [Age of Steam](rules/age-of-steam/) | 1-6 | 120 min | Martin Wallace | ✅ |
| [Aggravation](rules/aggravation/) | 2-6 | 30-45 min | CO-5 Company | ⚠️ |
| [Agincourt](rules/agincourt/) | 2 | 120 min | Jim Dunnigan | ⚠️ |
| [Agon](rules/agon/) | 2 | 30-60 min | Unknown (traditional) | ⚠️ |
| [Agricola](rules/agricola/) | 1-5 | 30-150 min | Uwe Rosenberg | ✅ |
| [Agricola Express](rules/agricola-express/) | 1-4 | 45-60 min | Jesse McGatha | ✅ |
| [Agricola: All Creatures Big and Small](rules/agricola-all-creatures-big-and-small/) | 2 | 30 min | Uwe Rosenberg | ✅ |
| [Air Assault on Crete](rules/air-assault-on-crete/) | 2 | 120-300 min | Randall Reed, Vance von Borries | ⚠️ |
| [Air Baron](rules/air-baron/) | 2-6 | 120-180 min | G.W. "Jerry" D'Arcey | ❗ |
| [Air War: Modern Tactical Air Combat](rules/air-war/) | 2+ | 60-240 min | David C. Isby | ⚠️ |
| [Airborne in My Pocket](rules/airborne-in-my-pocket/) | 1-2 | 15 min | Rik Falch | ⚠️ |
| [Airlines Europe](rules/airlines-europe/) | 2-5 | 75 min | Alan R. Moon | ✅ |
| [Airships](rules/airships/) | 2-4 |  | Andreas Seyfarth | ✅ |
| [Akron](rules/akron/) | 2 | 30-60 min | Cameron Browne | ⚠️ |
| [Akropolis](rules/akropolis/) | 2-4 | 25 min | Jules Messaud | ✅ |
| [Aku Ankka](rules/aku-ankka/) | 2-6 | 30-60 min | Unknown | ⚠️ |
| [Aladdin's Dragons](rules/aladdin-s-dragons/) | 3-5 |  | Richard Breese | ⚠️ |
| [Alaric the Goth: Fall of the Western Roman Empire](rules/alaric-the-goth-fall-of-the-western-roman-empire/) | 1-7 | 120 min | Paul L. Van Patten, Jr. | ⚠️ |
| [Alaska](rules/alaska/) | 2-4 | 45 min | Reinhold Wittig | ⚠️ |
| [Alcazar](rules/alcazar/) | 2 | 15-30 min | Martin Davison | ⚠️ |
| [Alchemists](rules/alchemists/) | 2-4 | 120 min | Matus Kotry | ✅ |
| [Alemungula](rules/alemungula/) | 2 | 15-30 min | Traditional | ⚠️ |
| [Alexander the Great](rules/alexander-the-great/) | 2 | 120-180 min | Gary Gygax | ⚠️ |
| [Alhambra](rules/alhambra/) | 2-6 |  | Dirk Henn | ✅ |
| [Alias](rules/alias/) | 4+ |  | Tactic Games | ⚠️ |
| [Alien Contact: Extraterrestrial Empires in Conflict](rules/alien-contact-extraterrestrial-empires-in-conflict/) | 2-6 | 180-360 min | Unknown | ⚠️ |
| [Alien Contact: Extraterrestrial Empires in Conflict](rules/alien-contact/) | 2-6 | 180-360 min | Jim Deupree | ⚠️ |
| [Alien Frontiers](rules/alien-frontiers/) | 2-4 | 60-90 min | Tory Niemann | ✅ |
| [Alien Space Battle Manual](rules/alien-space-battle-manual/) | 2 | 60-120 min | Lou Zocchi | ⚠️ |
| [Aliens](rules/aliens/) | 1-2 | 60-120 min | Barry Nakazono, David McKenzie | ⚠️ |
| [All The King's Men](rules/all-the-king-s-men/) | 2 | 15-30 min | Unknown | ❗ |
| [All-Star Baseball](rules/all-star-baseball/) | 2 | 60-90 min | Ethan Allen | ⚠️ |
| [Allegiance: War of Factions](rules/allegiance-war-of-factions/) | 2-6 |  | Andrew Grierson | ⚠️ |
| [Allenby's Blitzkrieg](rules/allenby-s-blitzkrieg/) | 1-2 | 240 min | Peter Schutze | ⚠️ |
| [Almirante](rules/almirante/) | 2-6 | 60-120 min | Jogos Almirante | ⚠️ |
| [Alpha Blitz](rules/alpha-blitz/) | 2-6 | 30 min | Mike Selinker | ⚠️ |
| [Alpha Nature](rules/alpha-nature/) | 2-6 | 30-60 min | Unknown | ⚠️ |
| [Alquerque](rules/alquerque/) | 2 |  |  | ⚠️ |
| [Altiplano](rules/altiplano/) | 2-5 | 60-120 min | Reiner Stockhausen | ✅ |
| [Ambush!](rules/ambush/) | 1 | 120-300 min | Eric Lee Smith, John Butterfield | ⚠️ |
| [American Megafauna](rules/american-megafauna/) | 1-4 | 120-300 min | Phil Eklund | ⚠️ |
| [Amerigo](rules/amerigo/) | 2-4 | 90 min | Stefan Feld | ✅ |
| [Amoeba Wars](rules/amoeba-wars/) | 2-6 | 120-180 min | Unknown | ⚠️ |
| [Amun-Re](rules/amun-re/) | 3-5 | 90 min | Reiner Knizia | ✅ |
| [AmuseAmaze](rules/amuseamaze/) | 2-6 | 30-45 min | Unknown | ⚠️ |
| [Anachronism](rules/anachronism/) | 2-4 | 10-30 min | John Kovaleski | ⚠️ |
| [Anagrams](rules/anagrams/) | 2+ |  |  | ⚠️ |
| [Anasazi](rules/anasazi/) | 2-4 | 30 min | Klaus-Jurgen Wrede | ⚠️ |
| [Ancestree](rules/ancestree/) | 2-6 | 30 min | Eric M. Lang | ⚠️ |
| [Anchors Aweigh!](rules/anchors-aweigh/) | 2-4 | 30 min | Unknown | ⚠️ |
| [Ancient Knowledge](rules/ancient-knowledge/) | 2-4 | 60-75 min | Remi Mathieu | ⚠️ |
| [Ancients](rules/ancients/) | 2 | 60-120 min | Bill Banks | ⚠️ |
| [Andantino](rules/andantino/) | 2 |  | David L. Smith | ⚠️ |
| [Andean Abyss](rules/andean-abyss/) | 1-4 | 180-360 min | Volko Ruhnke | ✅ |
| [Andor: The Family Fantasy Game](rules/andor-the-family-fantasy-game/) | 2-4 | 30-45 min | Inka Brand, Markus Brand | ✅ |
| [Android](rules/android/) | 3-5 | 120-240 min | Kevin Wilson, Daniel Clark | ✅ |
| [Android: Netrunner](rules/android-netrunner/) | 2 | 45 min | Richard Garfield, Lukas Litzsinger | ✅ |
| [Angola](rules/angola/) | 2-4 | 120-180 min | Phil Kendall, Roger Greenwood | ✅ |
| [Angry Birds: Knock on Wood](rules/angry-birds-knock-on-wood/) | 2-4 | 15 min |  | ⚠️ |
| [Animal Upon Animal](rules/animal-upon-animal/) | 2-4 | 15 min | Klaus Miltenberger | ✅ |
| [Animal Upon Animal: Balancing Bridge](rules/animal-upon-animal-balancing-bridge/) | 2-4 | 15-20 min | Klaus Miltenberger | ⚠️ |
| [Animouv](rules/animouv/) | 2-4 | 15-20 min | Martin Nedergaard Andersen | ⚠️ |
| [Anno 1503](rules/anno-1503/) | 2-4 | 60-120 min | Klaus Teuber | ⚠️ |
| [Anno 1701](rules/anno-1701/) | 3-4 | 90-120 min | Klaus Teuber | ⚠️ |
| [Ant Wars](rules/ant-wars/) | 2-4 | 60-120 min | Jason McAllister | ⚠️ |
| [Anti-Monopoly](rules/anti-monopoly/) | 2-6 | 60-120 min | Ralph Anspach | ✅ |
| [Antike](rules/antike/) | 2-6 | 90-120 min | Mac Gerdts | ✅ |
| [Antike Duellum](rules/antike-duellum/) | 2 | 60-90 min | Mac Gerdts | ✅ |
| [Antler Island](rules/antler-island/) | 3-4 | 35-45 min | Fraser Lamont, Gordon Lamont | ✅ |
| [Ants](rules/ants/) | 2-4 | 60-120 min | Simone Luciani | ⚠️ |
| [Ants in the Pants](rules/ants-in-the-pants/) | 2-4 | 10 min | Uncredited | ⚠️ |
| [Anzio](rules/anzio/) | 2 | 180-540 min | Tom Oleson, Dave Williams | ⚠️ |
| [Apocalypse](rules/apocalypse/) | 2 | 15 min | C.S. Elliott | ⚠️ |
| [Apples to Apples](rules/apples-to-apples/) | 4-10 | 30 min | Matthew Kirby, Mark Alan Osterhaus | ✅ |
| [Aqua Romana](rules/aqua-romana/) | 2-4 | 60 min | Martin Schlegel | ✅ |
| [Aqualin](rules/aqualin/) | 2 | 20 min | Marcello Bertocchi | ✅ |
| [Aquaretto](rules/aquaretto/) | 2-5 | 45 min | Michael Schacht | ✅ |
| [Aquarius](rules/aquarius/) | 2-5 | 20 min | Andrew Looney | ⚠️ |
| [Aquatika](rules/aquatika/) | 2 | 15-20 min | Alexandre Droit | ⚠️ |
| [Arab-Israeli Wars](rules/arab-israeli-wars/) | 2 | 60-240 min | Unknown | ⚠️ |
| [Arbolito](rules/arbolito/) | 1-6 | 15-20 min | Arno Steinwender | ⚠️ |
| [Arborea](rules/arborea/) | 1-5 | 60-120 min | Caezar Al Jassar, Kuly | ✅ |
| [Arcanor](rules/arcanor/) | 2 | 20-40 min | Unknown | ⚠️ |
| [Archipelago](rules/archipelago/) | 2-5 | 90-240 min | Christophe Boelinger | ✅ |
| [Architects of the West Kingdom](rules/architects-of-the-west-kingdom/) | 1-5 | 60-80 min | Shem Phillips, S J MacDonald | ✅ |
| [Arcs](rules/arcs/) | 2-4 | 60-120 min | Cole Wehrle | ✅ |
| [Are You the Traitor?](rules/are-you-the-traitor/) | 4-10 | 10-30 min | Andrew Looney | ⚠️ |
| [Arena of Death](rules/arena-of-death/) | 2-6 | 60-120 min | David James Ritchie, Redmond A. Simonsen | ⚠️ |
| [Arena: Roma II](rules/arena-roma-ii/) | 2 | 60 min | Stefan Feld | ✅ |
| [Argent: The Consortium](rules/argent-the-consortium/) | 2-5 | 60-150 min | Trey Chambers | ✅ |
| [Ark Nova](rules/ark-nova/) | 1-4 | 90-150 min | Mathias Wigge | ✅ |
| [Arkadia](rules/arkadia/) | 2-4 | 60 min | Rüdiger Dorn | ✅ |
| [Arkham Express](rules/arkham-express/) | 1-4 | 30 min | David Willems | ❗ |
| [Arkham Horror (2nd Edition)](rules/arkham-horror-2nd-edition/) | 1-8 | 120-240 min | Richard Launius, Kevin Wilson | ✅ |
| [Arkham Horror (Third Edition)](rules/arkham-horror-third-edition/) | 1-6 | 120-180 min | Nikki Valens | ✅ |
| [Arkham Horror First Edition](rules/arkham-horror-first-edition/) | 1-8 | 120-240 min | Richard Launius | ⚠️ |
| [Armada](rules/armada/) | 2-4 | 90-120 min | Philippe des Pallières, Patrice Pillet | ⚠️ |
| [Armageddon](rules/armageddon/) | 3-4 | 90-120 min | Chris Marling, David Thompson | ✅ |
| [Armies of Arcana](rules/armies-of-arcana/) | 2+ | 120-240 min | Thane Morgan | ⚠️ |
| [Art Society](rules/art-society/) | 2-4 | 30-60 min | Mitch Wallace | ✅ |
| [Articulate!](rules/articulate/) | 4-20+ | 60 min | Andrew Bryceson | ✅ |
| [Artifact](rules/artifact/) | 2-5 | 60-90 min | Jeffrey D. Allers, Bernd Eisenstein | ⚠️ |
| [Artus](rules/artus/) | 2-4 | 60 min | Michael Kiesling, Wolfgang Kramer | ✅ |
| [Arydia: The Paths We Dare Tread](rules/arydia-the-paths-we-dare-tread/) | 1-4 | 60-120 min | Brian Van Slyke, Karington Hess | ⚠️ |
| [Asara](rules/asara/) | 2-4 | 45 min | Michael Kiesling, Wolfgang Kramer | ❗ |
| [Ascending Empires](rules/ascending-empires/) | 2-4 | 75 min | Ian Cooper | ⚠️ |
| [Ascension: Deckbuilding Game](rules/ascension-deckbuilding-game/) | 1-4 | 30 min | Justin Gary, Robert Dougherty, Brian Kibler | ⚠️ |
| [ASG Baseball](rules/asg-baseball/) | 2 | 60-120 min | George Gerney | ❗ |
| [Ashtapada](rules/ashtapada/) | 2-4 | 30-60 min | Traditional | ⚠️ |
| [Asia Engulfed](rules/asia-engulfed/) | 2 | 360-540 min | Jesse Evans, Rick Young | ✅ |
| [Assault Across the Suez](rules/assault-across-the-suez/) | 2 | 120-180 min | uncredited | ⚠️ |
| [Assault on Hoth: The Empire Strikes Back](rules/assault-on-hoth-the-empire-strikes-back/) | 2 | 60-90 min | Paul Murphy | ✅ |
| [Asteroid](rules/asteroid/) | 2 | 60-90 min | Marc Miller, Frank Chadwick | ⚠️ |
| [Asteroid Pirates](rules/asteroid-pirates/) | 2-4 | 60-120 min | Stephen V. Cole | ⚠️ |
| [Asteroyds](rules/asteroyds/) | 2-6 | 60 min | Guillaume Blossier, Frédéric Henry | ✅ |
| [Astoria](rules/astoria/) | 3-5 | 45-60 min | Rüdiger Dorn | ⚠️ |
| [Astrotime](rules/astrotime/) | 2-6 | 30-45 min | uncredited | ⚠️ |
| [Astérix et la Potion magique](rules/ast-rix-et-la-potion-magique/) | 2-6 | 30-45 min | uncredited | ❗ |
| [At the Gates of Loyang](rules/at-the-gates-of-loyang/) | 1-4 | 60-120 min | Uwe Rosenberg | ✅ |
| [Atlanta](rules/atlanta/) | 3-6 | 90-120 min | John Bohrer | ⚠️ |
| [Atlantic Wall](rules/atlantic-wall/) | 2-3 | 600+ min | Courtney F. Allen | ⚠️ |
| [Atlas & Zeus](rules/atlas-zeus/) | 2 | 30-45 min | Reiner Knizia | ⚠️ |
| [Aton](rules/aton/) | 2 | 30-45 min | Thorsten Gimmler | ✅ |
| [Attack of the Mutants!](rules/attack-of-the-mutants/) | 2-4 | 60-90 min | Mike Carr | ⚠️ |
| [Attack!](rules/attack/) | 2-6 | 120-240 min | Glenn Drover | ✅ |
| [Attacktix Battle Figure Game Marvel Superheroes](rules/attacktix-battle-figure-game-marvel-superheroes/) | 2+ | 15-30 min | uncredited (Hasbro) | ⚠️ |
| [Attacktix Battle Figure Game: Star Wars](rules/attacktix-battle-figure-game-star-wars/) | 2+ | 15-30 min | uncredited (Hasbro) | ✅ |
| [Attangle](rules/attangle/) | 2 | 20 min | Dieter Stein | ✅ |
| [Attika](rules/attika/) | 2-4 | 60 min | Marcel-André Casasola Merkle | ⚠️ |
| [Attila](rules/attila/) | 2-5 | 45 min | Karl-Heinz Schmiel | ✅ |
| [Auf Achse](rules/auf-achse/) | 2-6 |  | Wolfgang Kramer | ✅ |
| [Auf die Nüsse!](rules/auf-die-n-sse/) | 2-4 | 20 min | uncredited | ⚠️ |
| [Aurignac](rules/aurignac/) | 2-3 | 60-90 min | uncredited (Oka Luda Editions) | ⚠️ |
| [Ausbrecher AG](rules/ausbrecher-ag/) | 2-6 | 30-45 min | Michael Antonow, Jörg Rüdenauer | ⚠️ |
| [Austerlitz](rules/austerlitz/) | 2 | 120-240 min | uncredited | ❗ |
| [Australia](rules/australia/) | 2-5 | 60 min | Wolfgang Kramer, Michael Kiesling | ⚠️ |
| [Automobile](rules/automobile/) | 3-5 | 120 min | Martin Wallace | ⚠️ |
| [Avalam](rules/avalam/) | 2 | 30 min | Philippe Deweys | ⚠️ |
| [Avalanche](rules/avalanche/) | 2-6 | 15 min | Frank W. Sinden | ⚠️ |
| [Avatar: The Last Airbender Trading Card Game](rules/avatar-the-last-airbender-trading-card-game/) | 2 | 20-40 min | uncredited (Upper Deck) | ⚠️ |
| [Ave Caesar](rules/ave-caesar/) | 3-6 | 30 min | Wolfgang Riedesser | ✅ |
| [Awithlaknakwe](rules/awithlaknakwe/) | 2 | 30-60 min | Traditional (Zuni) | ⚠️ |
| [Axiom](rules/axiom/) | 2 | 30 min | Michael Seal | ⚠️ |
| [Axis & Allies Anniversary Edition](rules/axis-allies-anniversary-edition/) | 2-6 | 360 min | Larry Harris Jr. | ✅ |
| [Axis & Allies: Battle of the Bulge](rules/axis-allies-battle-of-the-bulge/) | 2 | 180-240 min | Larry Harris Jr. | ❗ |
| [Axis & Allies: D-Day](rules/axis-allies-d-day/) | 2-3 | 120 min | Larry Harris Jr. | ✅ |
| [Axis & Allies: Europe](rules/axis-allies-europe/) | 2 to 4 |  | Larry Harris | ✅ |
| [Axis & Allies: Guadalcanal](rules/axis-allies-guadalcanal/) | 2 | 120-180 min | Larry Harris | ✅ |
| [Aye, Dark Overlord!](rules/aye-dark-overlord/) | 4-6 | 30 min | Fabrizio Bonifacio, Massimiliano Enrico | ✅ |
| [Ayoayo](rules/ayoayo/) | 2 | 15-30 min | Traditional (Yoruba) | ⚠️ |
| [Aztec](rules/aztec/) | 2-4 | 45-60 min | Victor Melo Barbero | ✅ |
| [Azul](rules/azul/) | 2-4 | 30-45 min | Michael Kiesling | ✅ |

### B

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [B-17, Queen of the Skies](rules/b-17-queen-of-the-skies/) | 1 | 60-120 min | Glen Frank | ⚠️ |
| [Babel](rules/babel/) | 2 | 30-60 min | Uwe Rosenberg, Hagen Dorgathen | ✅ |
| [Babylon 5: A Call to Arms](rules/babylon-5-a-call-to-arms/) | 2+ | 60-180 min | Matthew Sprange | ⚠️ |
| [Backgammon](rules/backgammon/) | 2 | 30 min | Traditional | ✅ |
| [Baden-Württemberg Catan](rules/baden-w-rttemberg-catan/) | 3-4 | 75 min | Klaus Teuber | ⚠️ |
| [Bagatelle](rules/bagatelle/) | 2+ | 15-30 min | Traditional | ⚠️ |
| [Bagh-Chal](rules/bagh-chal/) | 2 | 15 min | Traditional | ⚠️ |
| [Bailout! The Game](rules/bailout-the-game/) | 2-6 | 45-60 min | Jordy Sopourn, Shari Sopourn | ❗ |
| [Bakari](rules/bakari/) | 2 | 20-30 min | uncredited (Tactic) | ⚠️ |
| [Bakschisch](rules/bakschisch/) | 3-6 | 30-45 min | Bernhard Lach, Uwe Rapp | ⚠️ |
| [Balconia](rules/balconia/) | 2 | 15-20 min | Hrachya Hakobyan | ⚠️ |
| [Balderdash](rules/balderdash/) | 2+ | 60 min |  | ✅ |
| [Balloon Cup](rules/balloon-cup/) | 2 | 30 min | Stephen Glenn | ✅ |
| [Banana Express](rules/banana-express/) | 2-4 | 20-30 min | uncredited | ⚠️ |
| [BANG! The Bullet!](rules/bang-the-bullet/) | 3-8 | 20-40 min | Emiliano Sciarra | ✅ |
| [Banqi](rules/banqi/) | 2 | 10-30 min |  | ⚠️ |
| [Bao](rules/bao/) | 2 | 30-60 min |  | ⚠️ |
| [Barbarian Prince](rules/barbarian-prince/) | 1 | 60-180 min | Arnold Hendrick | ✅ |
| [Barbarossa](rules/barbarossa/) | 3-4 | 60 min | Klaus Teuber | ✅ |
| [Barbie Queen of the Prom](rules/barbie-queen-of-the-prom/) | 2-4 | 30-60 min |  | ⚠️ |
| [Baron](rules/baron/) | 2-5 | 60 min | Franz Gaudois | ⚠️ |
| [Barons](rules/barons/) | 3-5 | 60-90 min | Isaac Shalev | ⚠️ |
| [Barrage](rules/barrage/) | 1-4 | 60-120 min | Tommaso Battista, Simone Luciani | ⚠️ |
| [Barragoon](rules/barragoon/) | 2 | 20-120 min | Robert Witter, Frank Warneke | ✅ |
| [Bashni](rules/bashni/) | 2 | 20-45 min |  | ⚠️ |
| [Baston](rules/baston/) | 2-4 | 45-60 min | uncredited | ⚠️ |
| [Bataclan](rules/bataclan/) | 2-6 | 20 min |  | ⚠️ |
| [Batik](rules/batik/) | 2 | 10-15 min | Kris Burm | ⚠️ |
| [Battle Cattle: The Card Game](rules/battle-cattle-the-card-game/) | 2-6 | 30-60 min | Creede Lambard, Sharleen Lambard | ✅ |
| [Battle for Armageddon](rules/battle-for-armageddon/) | 2 | 120-180 min | Jervis Johnson, Bill King | ✅ |
| [Battle for Germany](rules/battle-for-germany/) | 2 | 120-180 min | James F. Dunnigan | ⚠️ |
| [Battle for Moscow](rules/battle-for-moscow/) | 2 |  |  | ❗ |
| [Battle for Rokugan](rules/battle-for-rokugan/) | 2-5 | 60-90 min |  | ✅ |
| [Battle of the Bulge](rules/battle-of-the-bulge/) | 2 | 120-240 min | James F. Dunnigan | ⚠️ |
| [Battle Over Britain](rules/battle-over-britain/) | 2 | 120-240 min | David C. Isby | ❗ |
| [Battle Rider](rules/battle-rider/) | 2 | 120-240 min | Frank Chadwick | ❗ |
| [Battle Sheep](rules/battle-sheep/) | 2-4 | 15 min | Francesco Rotta | ✅ |
| [Battle-Sphere](rules/battle-sphere/) | 2 | 60-120 min | Unknown | ❗ |
| [Battlecars](rules/battlecars/) | 2-6 | 60-120 min | Gary Chalk, Ian Livingstone | ✅ |
| [BattleCON: War of Indines](rules/battlecon-war-of-indines/) | 2 | 20-60 min | D. Brad Talton Jr. | ✅ |
| [BattleForce](rules/battleforce/) | 2 | 60-180 min | FASA Corporation | ❗ |
| [Battleground](rules/battleground/) | 2 | 60-120 min | Robert Dougherty, Chad Ellis | ⚠️ |
| [Battleground: Crossbows & Catapults](rules/battleground-crossbows-catapults/) | 2 | 15-30 min | Uncredited | ⚠️ |
| [Battlelords](rules/battlelords/) | 2 | 30-60 min | Lawrence R. Sims | ❗ |
| [BattleLore](rules/battlelore/) | 2 | 60-90 min | Richard Borg | ❗ |
| [Battles for a Continent](rules/battles-for-a-continent/) | 2 | 60-120 min | Perry Moore | ⚠️ |
| [Battles for the Ardennes](rules/battles-for-the-ardennes/) | 2 | 60-180 min | Danny S. Parker | ⚠️ |
| [Battles of the Third Age](rules/battles-of-the-third-age/) | 2 | 120-180 min | Roberto Di Meglio, Marco Maggi, Francesco Nepitello | ❗ |
| [Battles of Westeros](rules/battles-of-westeros/) | 2 |  | Robert A. Kouba (game design and development); inspired by the game system created by Richard Borg | ✅ |
| [Battleship](rules/battleship/) | 2 | 30 min |  | ⚠️ |
| [BattleSpace](rules/battlespace/) | 2 | 120-240 min | FASA Corporation | ⚠️ |
| [Battlestar Galactica Collectable Card Game](rules/battlestar-galactica-collectable-card-game/) | 2 | 30-60 min | WizKids | ⚠️ |
| [Battlestar Galactica: The Board Game](rules/battlestar-galactica-the-board-game/) | 3-6 | 120-180 min | Corey Konieczka | ✅ |
| [Battlesuit](rules/battlesuit/) | 2 | 60-120 min | Steve Jackson | ⚠️ |
| [BattleTech](rules/battletech/) | 2+ | 60-180 min | Jordan Weisman, L. Ross Babcock III | ✅ |
| [BattleTech Collectible Card Game](rules/battletech-collectible-card-game/) | 2 | 30-60 min | Richard Garfield | ⚠️ |
| [BattleTech: BattleTroops](rules/battletroops/) | 2+ | 60-180 min | FASA Corporation | ❗ |
| [BattleTech: CityTech](rules/citytech/) | 2-6 | 60-180 min | FASA Corporation | ⚠️ |
| [Battling Tops](rules/battling-tops/) | 2-4 | 15 min | Richard C. Levy | ✅ |
| [Bau Cua Ca Cop](rules/bau-cua-ca-cop/) | 2+ | 15-30 min |  | ⚠️ |
| [Bauernhof-Bande](rules/bauernhof-bande/) | 2-4 | 15 min | Unknown | ⚠️ |
| [Bauernroulette](rules/bauernroulette/) | 2-6 | 15-30 min | Traditional | ⚠️ |
| [Bauernschlau](rules/bauernschlau/) | 2-6 | 45 min | Unknown | ⚠️ |
| [Bausack](rules/bausack/) | 2-4 |  | Klaus Zoch | ✅ |
| [Beachhead: A Game of Island Invasions in the South Pacific 1942-1944](rules/beachhead-a-game-of-island-invasions-in-the-south-pacific-1942-1944/) | 2 | 60-120 min | Michael Matheny | ⚠️ |
| [Beagle-opoly](rules/beagle-opoly/) | 2-6 | 60-90 min | Late for the Sky | ⚠️ |
| [Beast](rules/beast/) | 2-4 | 60-90 min | Aron Midhall, Elon Midhall, Assar Pettersson | ✅ |
| [Beat the Buzzard](rules/beat-the-buzzard/) | 3-5 | 20 min | Alex Randolph | ⚠️ |
| [Bed Bugs](rules/bed-bugs/) | 2-3 | 5-10 min | Uncredited | ⚠️ |
| [Beda Fomm](rules/beda-fomm/) | 2 | 120 min | Frank Chadwick | ❗ |
| [Beer Empire](rules/beer-empire/) | 2-4 | 60-90 min | Filip Glowacz | ⚠️ |
| [Before the Wind](rules/before-the-wind/) | 2-4 | 75-90 min | Torsten Landsvogt | ⚠️ |
| [Belfort](rules/belfort/) | 2-5 | 90-120 min | Jay Cormier, Sen-Foong Lim | ✅ |
| [Belratti](rules/belratti/) | 3-7 | 20-40 min | Michael Loth | ⚠️ |
| [Belter](rules/belter/) | 2-4 | 120-240 min | Frank Chadwick, Marc Miller | ⚠️ |
| [Bendomino](rules/bendomino/) | 2-4 | 10-20 min | Thierry Denoual | ⚠️ |
| [Beowulf: The Legend](rules/beowulf-the-legend/) | 2-5 | 60-90 min | Reiner Knizia | ⚠️ |
| [Beppo der Bock](rules/beppo-der-bock/) | 2-4 | 15 min | Peter Schackert, Klaus Zoch | ⚠️ |
| [Berlin '85: The Enemy at the Gates](rules/berlin-85-the-enemy-at-the-gates/) | 2 | 120-240 min | James F. Dunnigan | ✅ |
| [Bermuda Triangle](rules/bermuda-triangle/) | 2-4 | 45-60 min |  | ✅ |
| [Bermude](rules/bermude/) | 2-4 | 20-30 min | Unknown | ⚠️ |
| [Betrayal at House on the Hill](rules/betrayal-at-house-on-the-hill/) | 3-6 | 60 min | Bruce Glassco | ✅ |
| [Beyblade Trading Card Game](rules/beyblade-trading-card-game/) | 2 | 15-30 min | Mike Mulvihill | ❗ |
| [Bezzerwizzer](rules/bezzerwizzer/) | 2-4 teams | 30-60 min | Jes Moller | ✅ |
| [Biblios](rules/biblios/) | 2-4 | 30 min | Steve Finn | ⚠️ |
| [Big Adventure](rules/big-adventure/) | 2-4 | 30-60 min | Unknown | ❗ |
| [Big Boss](rules/big-boss/) | 2-6 | 60-90 min | Wolfgang Kramer | ⚠️ |
| [Big Elementary School Game](rules/big-elementary-school-game/) | 2-6 | 30-45 min | Unknown | ❗ |
| [Big Kini](rules/big-kini/) | 2-4 | 60-90 min | Lorenz Kutschke | ⚠️ |
| [Billabong](rules/billabong/) | 2 | 30-45 min | Eric Solomon | ⚠️ |
| [Bindle Rails](rules/bindle-rails/) | 2-6 | 120-180 min | Jack Neal | ⚠️ |
| [Bismarck](rules/bismarck/) | 2 | 120-240 min | Charles S. Roberts | ✅ |
| [Bitin' Off Hedz](rules/bitin-off-hedz/) | 2-8 | 20-30 min | James Ernest | ✅ |
| [Bits](rules/bits/) | 1-4 | 20-30 min | Ariel Laden | ⚠️ |
| [Bizingo](rules/bizingo/) | 2 | 30-45 min | Uncredited | ⚠️ |
| [Black Book: The Board Game](rules/black-book-the-board-game/) | 1-4 | 60-120 min | Unknown | ⚠️ |
| [Black Box](rules/black-box/) | 1-2 | 30 min | Eric Solomon | ⚠️ |
| [Black Friday](rules/black-friday/) | 2-5 | 45-60 min | Friedemann Friese | ✅ |
| [Black Hole](rules/black-hole/) | 2 | 10-15 min | Wal Joris | ⚠️ |
| [Blackbeard](rules/blackbeard/) | 1-5 | 120-300 min | Richard H. Berg | ✅ |
| [Bladestorm](rules/bladestorm/) | 2+ | 60-180 min | Bruce Neidlinger | ⚠️ |
| [Bleach TCG](rules/bleach-tcg/) | 2 | 30-60 min | Score Entertainment | ❗ |
| [Blink](rules/blink/) | 2 | 1-2 min | Reinhard Staupe | ⚠️ |
| [Block Mania](rules/block-mania/) | 2 | 60-90 min | Richard Halliwell | ⚠️ |
| [Blockade](rules/blockade/) | 2-4 | 30-45 min | Philip Slater | ❗ |
| [Blokus](rules/blokus/) | 2-4 | 20-30 min | Bernard Tavitian | ✅ |
| [Blokus Duo](rules/blokus-duo/) | 2 | 15-30 min | Bernard Tavitian | ⚠️ |
| [Blood Bowl](rules/blood-bowl/) | 2 | 120 min | Jervis Johnson | ✅ |
| [Blood Bowl: Team Manager – The Card Game](rules/blood-bowl-team-manager-the-card-game/) | 2-4 | 90 min | Jay Little, Corey Konieczka | ✅ |
| [Blood Feud in New York](rules/blood-feud-in-new-york/) | 2-6 | 180-240 min | Kyle Weinandy | ⚠️ |
| [Blood on the Clocktower](rules/blood-on-the-clocktower/) | 5-20 | 30-120 min | Steven Medway | ❗ |
| [Blood Rage](rules/blood-rage/) | 2-4 | 60-90 min | Eric M. Lang | ✅ |
| [Blood Royale](rules/blood-royale/) | 3-5 | 180-240 min | Derek Carver | ⚠️ |
| [Bloodbath at the Sakarya](rules/bloodbath-at-the-sakarya/) | 2 | 120-240 min | Unknown | ⚠️ |
| [Bloody April: The Battle of Shiloh, 1862](rules/bloody-april-the-battle-of-shiloh-1862/) | 2 | 180-480 min | Richard Berg | ✅ |
| [Bloody Ridge](rules/bloody-ridge/) | 2 | 60-120 min | Kevin Zucker | ⚠️ |
| [Blox](rules/blox/) | 2-4 | 30-45 min | Wolfgang Kramer | ⚠️ |
| [Blue & Gray](rules/blue-gray/) | 2 | 60-120 min | Frank Davis | ✅ |
| [Blue & Gray: Four American Civil War Battles](rules/blue-gray-four-american-civil-war-battles/) | 2 | 60-120 min | John Young | ❗ |
| [Blue Max](rules/blue-max/) | 2-6 | 60-120 min | Phil Hall, John Harshman | ⚠️ |
| [Blue Moon City](rules/blue-moon-city/) | 2-4 | 60 min | Reiner Knizia | ✅ |
| [Bluffer](rules/bluffer/) | 4-12 | 30-45 min | Richard Gill | ⚠️ |
| [Boarding Party](rules/boarding-party/) | 1-2 | 60-120 min | Uncredited | ❗ |
| [Bobbin' Bumblebee](rules/bobbin-bumblebee/) | 2-4 | 10-15 min | Uncredited | ⚠️ |
| [Bomb Busters](rules/bomb-busters/) | 2-5 | 20-30 min | Hisashi Hayashi | ✅ |
| [Bommerz over da Sulphur River](rules/bommerz-over-da-sulphur-river/) | 1-5 | 45 min | Andy Chambers | ✅ |
| [Bonaparte at Marengo](rules/bonaparte-at-marengo/) | 2 | 120 min | Bowen Simmons | ✅ |
| [Bonkers!](rules/bonkers/) | 2-4 | 30 min | Paul J. Gruen | ✅ |
| [Bonnie and Clyde](rules/bonnie-and-clyde/) | 2-4 | 45 min | Mike Fitzgerald | ✅ |
| [Bookchase](rules/bookchase/) | 2-6 | 45-90 min | Uncredited | ⚠️ |
| [Boom, Bang, Gold](rules/boom-bang-gold/) | 2-4 | 20 min | Alexandre Emerit | ✅ |
| [Boomtown](rules/boomtown/) | 3-5 | 30 min | Bruno Cathala, Bruno Faidutti | ✅ |
| [Boonlake](rules/boonlake/) | 1-4 | 90-120 min | Alexander Pfister | ✅ |
| [Border Reivers](rules/border-reivers/) | 1-6 | 90-150 min | Ed Beach | ✅ |
| [Borderlands](rules/borderlands/) | 2-4 | 120-180 min | Bill Eberle, Jack Kittredge, Peter Olotka | ⚠️ |
| [Borneo](rules/borneo/) | 3-5 | 45-60 min | Marco Pranzo | ⚠️ |
| [Borodino](rules/borodino/) | 2 | 240-480 min | Richard Berg | ✅ |
| [Bosworth](rules/bosworth/) | 2-4 | 30-45 min | Ben Grossman | ⚠️ |
| [Bottle Imp](rules/bottle-imp/) | 2-6 | 30 min | Gunter Cornett | ✅ |
| [Bowl Bound](rules/bowl-bound/) | 2 | 120-180 min | Thomas R. Nicely | ✅ |
| [Brain Chain](rules/brain-chain/) | 2-4 | 30-90 min | Seth Brown | ❗ |
| [Brainstonz](rules/brainstonz/) | 2 | 15-30 min | Philippe Trudel | ⚠️ |
| [Brainstorm](rules/brainstorm/) | 2-6 | 30-45 min | Uncredited | ⚠️ |
| [Brandon the Brave](rules/brandon-the-brave/) | 2-4 | 15-20 min | Michael Kallauch | ⚠️ |
| [Brass: Birmingham](rules/brass-birmingham/) | 2-4 | 60-120 min | Martin Wallace, Gavan Brown, Matt Tolman | ✅ |
| [Brass: Lancashire](rules/brass-lancashire/) | 2-4 | 60-120 min | Martin Wallace | ✅ |
| [Brawl](rules/brawl/) | 2 | 1-5 min | James Ernest | ⚠️ |
| [Brax](rules/brax/) | 2 | 30-45 min | Frederic B. Denham | ⚠️ |
| [Breakaway Rider](rules/breakaway-rider/) | 2-6 | 45-60 min | Tom Dalgliesh, Lance Gutteridge | ⚠️ |
| [Breakout: Normandy](rules/breakout-normandy/) | 2 | 240-480 min | Don Greenwood | ⚠️ |
| [Breakscore](rules/breakscore/) | 2-4 | 20-45 min | Uncredited | ❗ |
| [Breakthrough](rules/breakthrough/) | 2 | 20 min | Dan Troyka | ⚠️ |
| [Breakthru](rules/breakthru/) | 2 | 30 min | Alex Randolph | ⚠️ |
| [Brew](rules/brew/) | 2-4 | 45-90 min | Stevo Torres | ✅ |
| [Brilliant Lances](rules/brilliant-lances/) | 2 | 120-240 min | Frank Chadwick, Dave Nilsen | ❗ |
| [Britannia](rules/britannia/) | 3-5 | 180-300 min | Lewis Pulsipher | ❗ |
| [Broadsides and Boarding Parties](rules/broadsides-and-boarding-parties/) | 2 | 60 min | Larry Harris | ✅ |
| [Broker](rules/broker/) | 2-5 | 30-45 min | Urs Hostettler | ⚠️ |
| [Broom Service](rules/broom-service/) | 2-5 | 45-75 min | Andreas Pelikan, Alexander Pfister | ✅ |
| [Bruges](rules/bruges/) | 2-4 | 60 min | Stefan Feld | ✅ |
| [Bruxelles 1893](rules/bruxelles-1893/) | 2-5 | 50-125 min | Etienne Espreman | ✅ |
| [Bubble Stories](rules/bubble-stories/) | 1-2 | 15 min | Matthew Dunstan | ✅ |
| [Buccaneer](rules/buccaneer/) | 3-5 | 30 min | Stefan Dorra | ✅ |
| [Buck Rogers](rules/buck-rogers/) | 2-4 | 15-30 min | Uncredited | ⚠️ |
| [Buck Rogers – Battle for the 25th Century](rules/buck-rogers-battle-for-the-25th-century/) | 2-6 | 120-240 min | Jeff Grubb | ✅ |
| [Buffy the Vampire Slayer Collectible Card Game](rules/buffy-the-vampire-slayer-collectible-card-game/) | 2 | 30-60 min | Score Entertainment | ✅ |
| [Bug Hunter](rules/bug-hunter/) | 2 | 60-120 min | Uncredited | ❗ |
| [Bug Race](rules/bug-race/) | 2-4 | 15-20 min | Uncredited | ❗ |
| [Bug-Eyed Monsters](rules/bug-eyed-monsters/) | 2 | 60-120 min | Greg Costikyan | ⚠️ |
| [Bug-opoly](rules/bug-opoly/) | 2-6 | 60-90 min | Uncredited | ⚠️ |
| [Bugs! Bugs! Bugs!](rules/bugs-bugs-bugs/) | 2-4 | 15-20 min | Uncredited | ⚠️ |
| [Bul](rules/bul/) | 2 | 30-60 min | Uncredited (Traditional) | ⚠️ |
| [Bull's-Eye Ball](rules/bull-s-eye-ball/) | 1+ | 10-15 min | Uncredited | ⚠️ |
| [Bunker Poker](rules/bunker-poker/) | 2-4 | 20 min | Tom Lehmann | ⚠️ |
| [Bunny Bunny Moose Moose](rules/bunny-bunny-moose-moose/) | 3-6 | 20 min | Vlaada Chvatil | ❗ |
| [Bunny Hops!](rules/bunny-hops/) | 4-16 | 30-45 min | Uncredited | ⚠️ |
| [Bunny Kingdom](rules/bunny-kingdom/) | 2-4 | 45 min | Richard Garfield | ✅ |
| [Burg Appenzell](rules/burg-appenzell/) | 2-4 | 30 min | Jens-Peter Schliemann, Bernhard Weber | ✅ |
| [Burg der 1000 Spiegel](rules/burg-der-1000-spiegel/) | 2-4 | 20-30 min | Inka Brand, Markus Brand | ⚠️ |
| [Burn Rate](rules/burn-rate/) | 2-4 | 60-90 min | Maureen Hiron | ⚠️ |
| [Burosh](rules/burosh/) | 2-6 | 15 min | Kyle Wernle | ❗ |
| [Bushido](rules/bushido/) | 3-5 | 90-120 min | Peer Sylvester | ⚠️ |
| [Button Men](rules/button-men/) | 2 | 10 min | James Ernest | ⚠️ |
| [BuyWord](rules/buyword/) | 1-4 | 30+ min | Sid Sackson | ✅ |
| [By the Sword!](rules/by-the-sword/) | 2 | 120-240 min | Uncredited | ⚠️ |
| [Byzanz](rules/byzanz/) | 3-6 | 30 min | Emanuele Ornella | ⚠️ |

### C

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Cacao](rules/cacao/) | 2-4 | 45 min | Phil Walker-Harding | ❗ |
| [Caesar](rules/caesar/) | 2 | 120-180 min | Robert Bradley | ⚠️ |
| [Caesar & Cleopatra](rules/caesar-cleopatra/) | 2 | 30-40 min | Wolfgang Lüdtke | ✅ |
| [Caesar's Legions](rules/caesar-s-legions/) | 2 | 120-240 min | James Dunnigan | ❗ |
| [Cafe International](rules/caf-international/) | 2-4 | 45 min | Rudi Hoffmann | ⚠️ |
| [Calamity](rules/calamity/) | 2-6 | 60-90 min | Andrew Lloyd Webber, Ian Livingstone, Derek Carver | ❗ |
| [Calico](rules/calico/) | 1-4 | 30-45 min | Kevin Russ | ✅ |
| [Camelot](rules/camelot/) | 2 | 30-45 min | George S. Parker | ⚠️ |
| [Camette](rules/camette/) | 2 | 10-20 min | Michael Wortley Nolan | ⚠️ |
| [Camp Granada](rules/camp-granada/) | 2-4 | 30-45 min | Uncredited | ⚠️ |
| [Campaign Manager 2008](rules/campaign-manager-2008/) | 2 | 30-45 min | Christian Leonhard, Jason Matthews | ⚠️ |
| [Campaign Trail](rules/campaign-trail/) | 1-6 | 90-120 min | Jeff Billings | ⚠️ |
| [Campaign Trail: The Game of Presidential Elections](rules/campaign-trail-the-game-of-presidential-elections/) | 2-6 | 60-120 min | Uncredited | ⚠️ |
| [Can't Stop](rules/can-t-stop/) | 2-4 | 30 min | Sid Sackson | ✅ |
| [Can't Stop Express](rules/can-t-stop-express/) | 2-99 | 20 min | Sid Sackson | ⚠️ |
| [Canadian Checkers](rules/canadian-checkers/) | 2 | 30-60 min | Traditional | ⚠️ |
| [Canal Grande](rules/canal-grande/) | 2 | 30-45 min | Alan R. Moon, Aaron Weissblum | ⚠️ |
| [Candamir: The First Settlers](rules/candamir-the-first-settlers/) | 2-4 | 90 min | Klaus Teuber | ✅ |
| [Candy Land](rules/candy-land/) | 2-4 | 10-15 min | Eleanor Abbott | ✅ |
| [Capitol](rules/capitol/) | 2-4 | 45-60 min | Alan R. Moon, Aaron Weissblum | ⚠️ |
| [Captain Flip](rules/captain-flip/) | 2-5 | 20 min | Paolo Mori, Remo Conzadori | ✅ |
| [Captain Silver](rules/captain-silver/) | 2-4 | 20 minutes | Wolfgang Dirscherl, Manfred Reindl | ✅ |
| [Captain Sonar](rules/captain-sonar/) | 2-8 | 45-60 minutes | Roberto Fraga, Yohan Lemonnier | ❗ |
| [Car Wars](rules/car-wars/) | 1-8 (best with 4-6) |  | Chad Irby and Steve Jackson | ✅ |
| [Carabande](rules/carabande/) | 2-8 | 30 minutes | Bill Payne | ✅ |
| [Carcassonne: The Castle](rules/carcassonne-the-castle/) | 2 | 30-45 min | Reiner Knizia | ⚠️ |
| [Carcassonne: The City](rules/carcassonne-the-city/) | 2-4 | 45-60 min | Klaus-Jurgen Wrede | ⚠️ |
| [Carcassonne: Wheel of Fortune](rules/carcassonne-wheel-of-fortune/) |  |  |  | ✅ |
| [Cardino](rules/cardino/) | 2-4 | 30 minutes | Uncredited (Milton Bradley) | ⚠️ |
| [Cardline: Animals](rules/cardline-animals/) | 2-8 | 15 minutes | Frédéric Henry | ✅ |
| [Careers](rules/careers/) | 2-6 | 60 minutes | James Cooke Brown | ⚠️ |
| [Caribbean](rules/caribbean/) | 2-4 | 30 minutes | Michail Antonow, Jens-Peter Schliemann | ✅ |
| [Carla Caramel](rules/carla-caramel/) | 1-6 | 10 minutes | Sara Zarian | ⚠️ |
| [Carnegie](rules/carnegie/) | 2-4 |  | Xavier Georges | ❗ |
| [Carnuta](rules/carnuta/) | 2-4 | 30-45 min | Yohan Goh, Hope S. Hwang, Gary Kim | ✅ |
| [Carolus Magnus](rules/carolus-magnus/) | 2-4 | 60 minutes | Leo Colovini | ✅ |
| [Carpe Diem](rules/carpe-diem/) | 2-4 | 45-75 minutes | Stefan Feld | ❗ |
| [Carson City](rules/carson-city/) | 2-5 | 90 minutes | Xavier Georges | ✅ |
| [Cartagena](rules/cartagena/) | 2-5 | 30-45 minutes | Leo Colovini | ✅ |
| [Cartographers: A Roll Player Tale](rules/cartographers-a-roll-player-tale/) | 1-100 | 30-45 minutes | Jordy Adan | ✅ |
| [Cascadia](rules/cascadia/) | 1-4 | 30-45 minutes | Randy Flynn | ✅ |
| [Castle Flutterstone](rules/castle-flutterstone/) | 2-4 | 15-25 min | Guido Hoffmann, Jens-Peter Schliemann | ⚠️ |
| [Castle of Magic](rules/castle-of-magic/) | 3-6 | 60-90 minutes | Mark Acres | ✅ |
| [Castle Panic](rules/castle-panic/) | 1-6 | 60 minutes | Justin De Witt | ❗ |
| [Castle Risk](rules/castle-risk/) | 2-6 | 90-120 minutes | Charles Phillips | ⚠️ |
| [Cat in the Box: Deluxe Edition](rules/cat-in-the-box-deluxe-edition/) | 2-5 | 30 minutes | Muneyuki Yokouchi | ⚠️ |
| [Catacombs](rules/catacombs/) | 2-5 |  | Aron West (Lead Designer, Third Edition); original edition co-designed by Ryan Amos and Marc Kelsey | ✅ |
| [Catan](rules/catan/) | 3-4 | 60-120 min | Klaus Teuber | ✅ |
| ↳ [Catan Geographies: Settlers of Hesse](rules/catan-geographies-settlers-of-hesse/) | 3-4 | 60-90 min | Klaus Teuber | ⚠️ |
| ↳ [Catan Scenarios: Frenemies](rules/catan-scenarios-frenemies/) | 3-6 | 45-90 min | Benjamin Teuber | ✅ |
| ↳ [Catan: Crop Trust](rules/catan-scenario-crop-trust/) | 3-4 | 75 minutes | Klaus Teuber, Benjamin Teuber | ✅ |
| [Catan Card Game (Event Cards Edition)](rules/catan-event-cards/) | 2 | 60-120 minutes | Klaus Teuber | ✅ |
| [Catan Dice Game](rules/catan-dice-game/) | 1-4 | 15-30 minutes | Klaus Teuber | ✅ |
| [Catan Geographies: Germany](rules/catan-geographies-germany/) | 3-4 | 60-90 minutes | Klaus Teuber, Benjamin Teuber | ⚠️ |
| [Catan Histories: Merchants of Europe](rules/catan-histories-merchants-of-europe/) | 3-4 | 90-120 minutes | Klaus Teuber | ⚠️ |
| [Catan Histories: Rise of the Inkas](rules/catan-histories-rise-of-the-inka/) | 3-4 | 90 minutes | Klaus Teuber, Benjamin Teuber | ✅ |
| [Catan Junior](rules/catan-junior/) | 2-4 | 30 minutes | Klaus Teuber | ✅ |
| [Catan: 3D Collector's Edition](rules/catan-3d-collector-s-edition/) | 3-4 | 60-90 minutes | Klaus Teuber | ⚠️ |
| [Catan: Ancient Egypt](rules/catan-ancient-egypt/) | 3-4 | 60-90 minutes | Klaus Teuber | ✅ |
| [Catan: Portable Edition](rules/catan-portable-edition/) | 3-4 | 60-90 minutes | Klaus Teuber | ✅ |
| [Catapult Feud](rules/catapult-feud/) | 2 | 20 min | Kristian Fosh | ⚠️ |
| [Cathedral](rules/cathedral/) | 2 | 20 min |  | ✅ |
| [Caverna: The Cave Farmers](rules/caverna-the-cave-farmers/) | 1-7 | 30-210 min | Uwe Rosenberg | ✅ |
| [Cavum](rules/cavum/) | 2-4 | 75-120 min | Wolfgang Kramer | ⚠️ |
| [Caylus](rules/caylus/) | 2-5 | 60-150 min | William Attia | ✅ |
| [Celestia](rules/celestia/) | 2-6 | 30 min | Aaron Weissblum | ✅ |
| [Celtica](rules/celtica/) | 2-4 | 45-60 min | Wolfgang Kramer, Michael Kiesling | ✅ |
| [Chainsaw Warrior](rules/chainsaw-warrior/) | 1 | 30-60 min | Stephen Hand | ⚠️ |
| [Chancellorsville 1863](rules/chancellorsville/) | 1-2 | 60-120 min | Maurice Suckling | ✅ |
| [Chandragupta](rules/chandragupta/) | 2 | 120-360 min | Stephen R. Welch | ✅ |
| [Chaos in the Old World](rules/chaos-in-the-old-world/) | 3-4 | 60-120 min | Eric M. Lang | ✅ |
| [Chapayev](rules/chapayev/) | 2 | 15-30 min |  | ⚠️ |
| [Chase](rules/chase/) | 2 | 30-60 min | Tom Kruszewski | ✅ |
| [Chaturanga](rules/chaturanga/) | 2 | 30-60 min |  | ⚠️ |
| [Checkers](rules/checkers/) | 2 | 30 min |  | ⚠️ |
| [Cheeky Monkey](rules/cheeky-monkey/) | 2-6 | 15 min | Reiner Knizia | ❗ |
| [Chess](rules/chess/) | 2 | 30-120 min |  | ✅ |
| [Chicago](rules/chicago/) | 2-4 | 30-45 min | Unknown | ⚠️ |
| [Chicken Chicken](rules/chicken-chicken/) | 2-8 | 15 min | Charles Bossart | ✅ |
| [Chill: Black Morn Manor](rules/chill-black-morn-manor/) | 2-8 | 60-120 min | Troy Denning | ⚠️ |
| [Chinatown](rules/chinatown/) | 2-5 | 60-90 min | Karsten Hartwig | ❗ |
| [Chinese Checkers](rules/chinese-checkers/) | 2-6 | 30 min |  | ✅ |
| [Chopstick Dexterity MegaChallenge 3000](rules/chopstick-dexterity-megachallenge-3000/) | 2-3 | 15-30 min | Seth Hiatt | ⚠️ |
| [Chromino](rules/chromino/) | 1-8 | 30 min | Louis Abraham | ✅ |
| [Chronicles of Crime](rules/chronicles-of-crime/) | 1-4 | 60-90 min | David Cicurel | ⚠️ |
| [Chunky Fighters](rules/chunky-fighters/) | 2-4 | 15-30 min | Nick Hayes | ⚠️ |
| [Cineplexity](rules/cineplexity/) | 4-10 | 30-60 min | Alan R. Moon, Aaron Weissblum | ⚠️ |
| [Circus Imperium](rules/circus-imperium/) | 2-6 | 60-120 min | L. Ross Babcock III, Sam Lewis, Jordan Weisman | ⚠️ |
| [Circus Maximus](rules/circus-maximus/) | 2-12 | 120-180 min | Avalon Hill | ❗ |
| [Citadel of Blood](rules/citadel-of-blood/) | 1-6 | 60-120 min | Mike McCulley, Dave Weller | ⚠️ |
| [Citadels](rules/citadels/) | 2-8 | 20-60 min | Bruno Faidutti | ✅ |
| [Cities](rules/cities/) | 2-4 | 45-60 min | Steve Finn, Phil Walker-Harding | ✅ |
| [Cities: Skylines – The Board Game](rules/cities-skylines-the-board-game/) | 1-4 | 40-70 min | Rustan Håkansson | ✅ |
| [Citizen X](rules/citizen-x/) | 4-12 | 30-45 min | Uncredited | ❗ |
| [City of Chaos](rules/city-of-chaos/) | 1-6 | 120-180 min | Martyn Oliver, Colin Thornton | ⚠️ |
| [City of Heroes Collectible Card Game](rules/city-of-heroes-collectible-card-game/) | 2 | 30 min | David Williams | ✅ |
| [City of Sorcerers](rules/city-of-sorcerers/) | 2-6 | 120-180 min | Steve Peek | ❗ |
| [City of the Great Machine](rules/city-of-the-great-machine/) | 1-4 | 45-90 min | German Tikhomirov | ✅ |
| [City States of Arklyrell](rules/city-states-of-arklyrell/) | 2-6 | 90-120 min | Lance Gutteridge | ❗ |
| [Civil War](rules/civil-war/) | 2 | 120-240 min | Eric Lee Smith | ⚠️ |
| [Civilization](rules/civilization/) | 2-4 | 120-240 min | Kevin Wilson | ❗ |
| [Civilization: The Boardgame](rules/civilization-the-boardgame/) | 2-6 | 120-240 min | Glenn Drover | ❗ |
| [Claim It!](rules/claim-it/) | 2-5 | 30-45 min | Günter Burkhardt | ⚠️ |
| [Clan War](rules/clan-war/) | 2 | 60-120 min | Alderac Entertainment Group | ❗ |
| [Clank!: A Deck-Building Adventure](rules/clank-a-deck-building-adventure/) | 2-4 | 30-60 min | Paul Dennen | ✅ |
| [Clans](rules/clans/) | 2-4 | 30 min | Leo Colovini | ✅ |
| [Clans of Caledonia](rules/clans-of-caledonia/) | 1-4 | 30-120 min | Juma Al-JouJou | ✅ |
| [Clash of the Gladiators](rules/clash-of-the-gladiators/) | 2-5 | 45 min | Reiner Knizia | ⚠️ |
| [Class Struggle](rules/class-struggle/) | 2-6 | 90 min | Bertell Ollman | ⚠️ |
| [Classical Diplomacy](rules/classical-diplomacy/) | 5-7 | 240-360 min | Andy Schwarz, Vincent Mous | ⚠️ |
| [Claustrophobia](rules/claustrophobia/) | 2 | 45 min | Croc | ❗ |
| [Cleopatra and the Society of Architects](rules/cleopatra-and-the-society-of-architects/) | 3-5 | 60 min | Bruno Cathala, Ludovic Maublanc | ❗ |
| [Click Clack](rules/click-clack/) | 2-4 | 15-20 min | Uncredited | ⚠️ |
| [Clobber](rules/clobber/) | 2 | 15 min | Michael H. Albert, J.P. Grossman, Richard Nowakowski | ⚠️ |
| [Clomping Creatures](rules/clomping-creatures/) | 2-4 | 15-30 min | Uncredited | ❗ |
| [Cloomba](rules/cloomba/) | 2-4 | 30-45 min | Darren Kisgen | ⚠️ |
| [Close Action: The Age of Fighting Sail Vol. 1](rules/close-action/) | 2-10 | 120-360 min | Mark A. Campbell | ⚠️ |
| [Close to the Border](rules/close-to-the-border/) | 2-4 | 30-45 min | Uncredited | ⚠️ |
| [CLOWN](rules/clown/) | 2-6 | 15 min | Haim Shafir | ⚠️ |
| [Clue: The Great Museum Caper](rules/clue-the-great-museum-caper/) | 2-4 | 30-45 min |  | ⚠️ |
| [Cluedo](rules/cluedo/) | 3-6 | 45 min | Anthony E. Pratt | ⚠️ |
| [Cluedo Master Detective](rules/cluedo-master-detective/) | 3-10 | 60-90 min | Anthony E. Pratt | ⚠️ |
| [Cluedo: Discover the Secrets](rules/cluedo-discover-the-secrets/) | 3-6 | 45 min |  | ⚠️ |
| [Co-opoly](rules/co-opoly/) | 3-6 | 60 min | Brian Van Slyke | ⚠️ |
| [Cobra: Game of the Normandy Breakout](rules/cobra-game-of-the-normandy-breakout/) | 2 | 120-240 min | James Dunnigan | ⚠️ |
| [Cockroach Duel](rules/cockroach-duel/) | 2 | 15-20 min | Jacques Zeimet | ❗ |
| [Coda](rules/coda/) | 2-4 | 15-30 min | Alex Randolph, Susumu Kawasaki | ⚠️ |
| [Codename: Kids Next Door TCG](rules/codename-kids-next-door-trading-card-game/) | 2 | 20-40 min | Uncredited | ❗ |
| [Codenames](rules/codenames/) | 4-8+ | 15 min | Vlaada Chvátil | ✅ |
| [Coerceo](rules/coerceo/) | 2 | 20-40 min | Mark Steere | ⚠️ |
| [Coffee Rush](rules/coffee-rush/) | 2-4 | 15-30 min |  | ⚠️ |
| [Cold War: CIA vs KGB](rules/cold-war-cia-vs-kgb/) | 2 | 30-60 min | Jérémy Pinget | ✅ |
| [Colomino](rules/colomino/) | 2-4 | 30 min | Haim Shafir | ⚠️ |
| [Colonial Diplomacy](rules/colonial-diplomacy/) | 2-7 | 240-360 min | Avalon Hill | ⚠️ |
| [Colonial Twilight: The French-Algerian War, 1954-62](rules/colonial-twilight-the-french-algerian-war-1954-62/) | 1-2 | 120-180 min | Brian Train | ❗ |
| [Colony](rules/colony/) | 1-4 | 45-60 min | Ted Alspach, Toryo Hojo, Yoshihisa Nakatsu | ⚠️ |
| [Colony Delta: Earth vs. Sigma Draconis](rules/colony-delta/) | 2 | 60-120 min | Uncredited | ❗ |
| [Coloretto](rules/coloretto/) | 3-5 | 30 min | Michael Schacht | ✅ |
| [Colorito](rules/colorito/) | 2 | 30 min |  | ✅ |
| [Colosseum](rules/colosseum/) | 3-5 | 60-90 min | Wolfgang Kramer, Markus Lübke | ✅ |
| [Colt Express](rules/colt-express/) | 2-6 | 30-40 min | Christophe Raimbault | ❗ |
| [Comanauts](rules/comanauts/) | 2-4 | 60-120 min | Jerry Hawthorne | ✅ |
| [Combat Commander: Europe](rules/combat-commander-europe/) | 2 | 60-180 min | Chad Jensen | ✅ |
| [Combat Commander: Pacific](rules/combat-commander-pacific/) | 2 | 60-180 min | Chad Jensen | ⚠️ |
| [Comet](rules/comet/) | 2-4 | 30-60 min | Daryl Andrews, Adrian Adamescu | ⚠️ |
| [Commander Chess](rules/commander-chess/) | 2 | 30-60 min | Hải Quý Nguyễn | ⚠️ |
| [Commands & Colors: Ancients](rules/commands-colors-ancients/) | 2 | 60 min | Richard Borg | ❗ |
| [Commands & Colors: Napoleonics](rules/commands-colors-napoleonics/) | 2 | 60 min | Richard Borg | ⚠️ |
| [Commonspoly](rules/commonspoly/) | 3-6 | 60-90 min |  | ✅ |
| [Complots](rules/complots/) | 2-8 | 15 min | Rikki Tahta | ⚠️ |
| [Composio](rules/composio/) | 2-6 | 30 min | Heinz Meister | ❗ |
| [Conan](rules/conan/) | 2-5 | 60-90 min | Frédéric Henry, Pascal Bernard, Antoine Bauza | ❗ |
| [Conan Collectible Card Game](rules/conan-collectible-card-game/) | 2 | 30-60 min | Jason Robinette | ⚠️ |
| [Concept](rules/concept/) | 4-12+ | 40 min | Alain Rivollet, Gaëtan Beaujannot | ✅ |
| [Concept Kids: Animals](rules/concept-kids-animals/) | 2-12 | 20 min | Alain Rivollet, Gaëtan Beaujannot | ✅ |
| [Concilium Urbis](rules/concilium-urbis/) | 1-6 |  | Daniel Fuster | ⚠️ |
| [Concordia](rules/concordia/) | 2-5 | 100 min | Mac Gerdts | ✅ |
| [Condottiere](rules/condottiere/) | 2-6 | 45 min | Dominique Ehrhard | ❗ |
| [Conflict](rules/conflict/) | 2-4 | 60 min | Unknown | ⚠️ |
| [Conflict of Heroes: Awakening the Bear! – Russia 1941-42](rules/conflict-of-heroes-awakening-the-bear-russia-1941-42/) | 2-4 | 60-120 min | Uwe Eickert | ✅ |
| [Conflict of Heroes: Storms of Steel! – Kursk 1943](rules/conflict-of-heroes-storms-of-steel-kursk-1943/) | 2-4 | 60-120 min | Uwe Eickert | ❗ |
| [ConHex](rules/conhex/) | 2 | 20-40 min | Michail Antonow | ⚠️ |
| [Connect 4x4](rules/connect-4x4/) | 2 | 10 min | Howard Wexler, Ned Strongin | ⚠️ |
| [Connect Four](rules/connect-four/) | 2 | 10 min | Howard Wexler, Ned Strongin | ❗ |
| [Conquest of the Empire](rules/conquest-of-the-empire/) | 2-6 | 180 min | Larry Harris Jr. | ⚠️ |
| [Conquistador: The Age of Exploration](rules/conquistador-the-age-of-exploration/) | 1-3 | 240-480 min | Richard Berg | ❗ |
| [Consentacle](rules/consentacle/) | 2 | 15-30 min | Naomi Clark | ✅ |
| [Conspirateurs](rules/conspirateurs/) | 2-4 | 30-45 min | Unknown (traditional French game) | ✅ |
| [Contrario](rules/contrario/) | 2-8 | 30 min | Didier L'Hérisson, Roberto Fraga, Matthieu Fraga | ⚠️ |
| [Cootie](rules/cootie/) | 2-4 | 15 min | William Schaper | ⚠️ |
| [CoraQuest](rules/coraquest/) | 1-4 | 45-75 min | Dan Hughes | ✅ |
| [Cosmic Coasters](rules/cosmic-coasters/) | 2-4 | 15-30 min | Andrew Looney | ✅ |
| [Cosmic Encounter](rules/cosmic-encounter/) | 3-5 | 60-120 min | Bill Eberle, Jack Kittredge, Bill Norton, Peter Olotka | ✅ |
| [Cosmic Wimpout](rules/cosmic-wimpout/) | 2-10 | 30 min | Unknown | ⚠️ |
| [Cottage Garden](rules/cottage-garden/) | 1-4 | 60 min | Uwe Rosenberg | ⚠️ |
| [Coup](rules/coup/) | 3-6 | 15 min | Rikki Tahta | ⚠️ |
| [Court of the Medici](rules/court-of-the-medici/) | 2 | 25 min | Jason Venter | ⚠️ |
| [Coyote](rules/coyote/) | 3-6 | 20 min | Spartaco Albertarelli | ✅ |
| [Cranium](rules/cranium/) | 4+ | 60 min | Richard Tait, Whit Alexander | ⚠️ |
| [Cranium Whoonu](rules/cranium-whoonu/) | 3-6 | 30 min | Cranium Inc. | ⚠️ |
| [Critter Kitchen](rules/critter-kitchen/) | 2-5 | 60-90 min | Alex Cutler, Peter C. Hayward | ✅ |
| [Crocodile Dentist](rules/crocodile-dentist/) | 2-4 | 5 min | Unknown | ⚠️ |
| [Crokinole](rules/crokinole/) | 2 or 4 | 30 min | Unknown (traditional) | ✅ |
| [Crossfire](rules/crossfire/) | 2 | 5-10 min | Unknown | ⚠️ |
| [Crows](rules/crows/) | 2-4 | 30-45 min | Tyler Sigman | ✅ |
| [Cry Havoc](rules/cry-havoc/) | 2-4 | 90-120 min | Grant Rodiek, Michal Oracz, Michal Walczak | ❗ |
| [Cryptid](rules/cryptid/) | 3-5 | 30-50 min | Hal Duncan, Ruth Veevers | ✅ |
| [Cthulhu 500](rules/cthulhu-500/) | 3-8 | 30-60 min | Jeff Tidball | ✅ |
| [Cthulhu Dice](rules/cthulhu-dice/) | 2-6 | 5-10 min | Steve Jackson | ✅ |
| [Cuba](rules/cuba/) | 2-5 | 75-120 min | Michael Rieneck, Stefan Stadler | ✅ |
| [Cuba Libre](rules/cuba-libre/) | 1-4 | 60-180 min | Jeff Grossman, Volko Ruhnke | ✅ |
| [Cuboro Tricky Ways](rules/cuboro-tricky-ways/) | 2-4 | 20-50 min | Johannes Guischard | ✅ |
| [Cutthroat Caverns](rules/cutthroat-caverns/) | 3-6 | 90 min | Curt Covert | ✅ |
| [Cyclades](rules/cyclades/) | 2-5 | 90 min | Bruno Cathala, Ludovic Maublanc | ✅ |
| [Cytosis: A Cell Biology Board Game](rules/cytosis-a-cell-biology-board-game/) | 2-5 |  |  | ✅ |
| [Cytosis: A Cell Biology Board Game](rules/cytosis/) | 2-5 | 60-90 min | John J. Coveyou | ⚠️ |

### D

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [D-Day](rules/d-day/) | 2 | 60-240 min | Charles S. Roberts | ⚠️ |
| [D-Day at Omaha Beach](rules/d-day-at-omaha-beach/) | 1-2 | 240-480 min | John H. Butterfield | ❗ |
| [D-Day Dice](rules/d-day-dice/) | 1-4 | 45-90 min | Emmanuel Aquin | ✅ |
| [D-Day: The Great Crusade](rules/d-day-the-great-crusade/) | 2-4 | 120-480 min | Danny Holte | ⚠️ |
| [D.A.K.](rules/d-a-k/) | 2 | 120-360 min | Unknown | ⚠️ |
| [Da Vinci's Challenge](rules/da-vinci-s-challenge/) | 2 | 20 min | unknown | ❗ |
| [Dablot Prejjesne](rules/dablot-prejjesne/) | 2 | 30-60 min |  | ⚠️ |
| [Dameo](rules/dameo/) | 2 | 30-60 min | Christian Freeling | ⚠️ |
| [Dance Arena 200](rules/dance-arena-200/) | 4+ | 30 min | Unknown | ⚠️ |
| [Dao](rules/dao/) | 2 | 10 min | Ben VanBuskirk, Jeff Pickering | ⚠️ |
| [Dark Emperor](rules/dark-emperor/) | 2 | 120-180 min | Charles Kibler | ⚠️ |
| [Dark Force](rules/dark-force/) | 2 | 30-60 min | Unknown | ⚠️ |
| [Dark Future](rules/dark-future/) | 2+ | 60-120 min | Games Workshop Design Team | ⚠️ |
| [Dark Millennium](rules/dark-millennium/) | 2 | 30-60 min | Unknown | ⚠️ |
| [Dark Moon](rules/dark-moon/) | 3-7 | 60-75 min | Evan Derrick | ✅ |
| [Dark Souls – The Board Game](rules/dark-souls-the-board-game/) | 1-4 | 90-120 min | David Carl, Alex Hall, Mat Hart, Rich Loxam | ❗ |
| [Dark Tower](rules/dark-tower/) | 1-4 | 60-120 min | Roger Burten, Alan Coleman, Vincent Erato | ⚠️ |
| [Darkest Crusade](rules/darkest-crusade/) | 1-2 | 120-360 min | Unknown | ⚠️ |
| [Darkover](rules/darkover/) | 2-4 | 60-120 min | Eon Products | ❗ |
| [Daruma](rules/daruma/) | 2-6 | 15-30 min | Maxence Berardo | ⚠️ |
| [Darwin's Dice](rules/darwin-s-dice/) | 2-6 | 15-30 min | Unknown | ⚠️ |
| [Darwin's Journey](rules/darwin-s-journey/) | 1-4 | 60-120 min | Simone Luciani, Nestore Mangone | ✅ |
| [Das Amulett](rules/das-amulett/) | 3-5 | 90-120 min | Reinhard Staupe | ⚠️ |
| [Das Bohnenspiel](rules/das-bohnenspiel/) | 2 | 15-30 min | Traditional | ⚠️ |
| [Das kaufmannische Talent](rules/das-kaufmannische-talent/) | 3-6 | 60-120 min | Unknown | ⚠️ |
| [Das Kleine Gespenst](rules/das-kleine-gespenst/) | 2-4 | 15-25 min | Kai Haferkamp | ⚠️ |
| [Dawn of the Dead](rules/dawn-of-the-dead/) | 2 | 60-120 min | John H. Butterfield | ⚠️ |
| [Daybreak](rules/daybreak/) | 1-4 | 60-90 min | Matt Leacock, Matteo Menapace | ❗ |
| [DDR-Reise](rules/ddr-reise/) | 2-6 | 30-60 min | Unknown | ❗ |
| [De Bellis Magistrorum Militum](rules/de-bellis-magistrorum-militum/) | 2 | 120-240 min | Phil Barker | ⚠️ |
| [De Kolonisten van de Lage Landen](rules/de-kolonisten-van-de-lage-landen/) | 3-5 | 75 min | Klaus Teuber | ⚠️ |
| [De l'Orc pour les braves](rules/de-l-orc-pour-les-braves/) | 4-7 | 40 min | Bruno Faidutti | ⚠️ |
| [De Ontembare Stad](rules/de-ontembare-stad/) | 2-5 | 90 min | Unknown | ⚠️ |
| [De Vulgari Eloquentia](rules/de-vulgari-eloquentia/) | 2-5 | 120 min | Mario Papini | ✅ |
| [Dead Last](rules/dead-last/) | 6-12 | 45-60 min | Matthew Grosso, Andy Patton | ⚠️ |
| [Dead of Winter: A Crossroads Game](rules/dead-of-winter-a-crossroads-game/) | 2-5 | 60-210 min | Jonathan Gilmour, Isaac Vega | ❗ |
| [Deadwood](rules/deadwood/) | 2-5 | 40 min | Loïc Lamy | ✅ |
| [Deadwood 1876](rules/deadwood-1876/) | 2-9 | 20-40 min | Travis Hancock | ✅ |
| [Deal Me In](rules/deal-me-in/) | 2-4 | 30-60 min | Unknown | ❗ |
| [Death Stacks](rules/death-stacks/) | 2 | 20 min | Stephen Euin Cobb | ❗ |
| [Deathwing](rules/deathwing/) | 1-2 | 120-180 min | Richard Halliwell, Jervis Johnson | ❗ |
| [Deckscape Crew vs Crew: The Pirates' Island](rules/deckscape-crew-vs-crew-the-pirates-island/) | 2-8 | 60 min | Martino Chiacchiera, Silvano Sorrentino | ❗ |
| [Deckscape: Behind the Curtain](rules/deckscape-behind-the-curtain/) | 1-6 | 60 min | Martino Chiacchiera, Silvano Sorrentino | ⚠️ |
| [Deckscape: Dracula's Castle](rules/deckscape-dracula-s-castle/) | 1-6 | 60 min | Martino Chiacchiera, Silvano Sorrentino | ⚠️ |
| [Deckscape: Escape from Alcatraz](rules/deckscape-escape-from-alcatraz/) | 1-6 | 60 min | Martino Chiacchiera, Silvano Sorrentino | ⚠️ |
| [Decktet](rules/decktet/) | 1-4 | 15-60 min | P.D. Magnus | ❗ |
| [Deconnaissance](rules/deconnaissance/) | 2-6 | 30-60 min | Unknown | ⚠️ |
| [Deep Sea Adventure](rules/deep-sea-adventure/) | 2-6 | 30 min | Jun Sasaki, Goro Sasaki | ✅ |
| [Deep Space Navigator](rules/deep-space-navigator/) | 2+ | 60 min | Unknown | ❗ |
| [Defenders of the Realm](rules/defenders-of-the-realm/) | 1-4 | 90-150 min | Richard Launius | ✅ |
| [Defenders of the Wild](rules/defenders-of-the-wild/) | 1-4 | 60-120 min | T. Alex Davis | ⚠️ |
| [Defifoo](rules/defifoo/) | 3-18 | 20 min | Unknown | ⚠️ |
| [Delir'phone](rules/delir-phone/) | 4-10 | 30-45 min | Unknown | ❗ |
| [Delve: The Dice Game](rules/delve-the-dice-game/) | 1 | 20 min | Drew Chamberlain | ⚠️ |
| [Demon's Run](rules/demon-s-run/) | 2-4 | 60-120 min | Michael S. Matheny | ⚠️ |
| [Demonlord](rules/demonlord/) | 2 | 120 min | Tom Moldvay | ⚠️ |
| [Demons: The Game of Evil Spirits](rules/demons/) | 2-4 | 60-120 min | Jim Dunnigan | ⚠️ |
| [Der wahre Walter](rules/der-wahre-walter/) | 4-10 | 45 min | Urs Hostettler | ⚠️ |
| [Descent: Journeys in the Dark](rules/descent-journeys-in-the-dark/) | 2-5 | 120-240 min | Kevin Wilson | ❗ |
| [Descent: Journeys in the Dark (Second Edition)](rules/descent-journeys-in-the-dark-second-edition/) | 2-5 | 120-180 min | Daniel Clark, Corey Konieczka, Adam Sadler, Kevin Wilson | ✅ |
| [Descent: Legends of the Dark](rules/descent-legends-of-the-dark/) | 1-4 | 120-180 min | Kara Centell-Dunk, Nathan I. Hajek | ✅ |
| ↳ [Descent: Legends of the Dark -- The Betrayer's War](rules/descent-legends-of-the-dark-the-betrayer-s-war/) | 1-4 | 180-240 min | Kara Centell-Dunk | ⚠️ |
| [Destination London](rules/destination/) | 2-4 | 30-60 min | Rachel Lowe | ⚠️ |
| [Destinies](rules/destinies/) | 1-3 | 90-150 min | Michal Golebiowski, Filip Milunski | ⚠️ |
| [Detective](rules/detective/) | 1-5 | 120-180 min | Ignacy Trzewiczek, Przemysław Rymer, Jakub Łapot | ✅ |
| [Detective Charlie](rules/detective-charlie/) | 1-5 | 20 min | Théo Rivière | ✅ |
| [Deus](rules/deus/) | 2-4 | 60-90 min | Sébastien Dujardin | ✅ |
| [Deutschlandreise](rules/deutschlandreise/) | 2-6 | 45-60 min | Unknown | ⚠️ |
| [Devil Bunny Hates the Earth](rules/devil-bunny-hates-the-earth/) | 2-5 | 30 min | James Ernest | ⚠️ |
| [Devil Bunny Needs a Ham](rules/devil-bunny-needs-a-ham/) | 2-6 | 20-30 min | James Ernest | ⚠️ |
| [Devil's Den](rules/devil-s-den/) | 1-2 | 120-240 min | David G. Martin, Leonard Millman | ⚠️ |
| [Diaballik](rules/diaballik/) | 2 | 30 min | Philippe Lefrancois | ⚠️ |
| [Diadem](rules/diadem/) | 2-6 | 180-360 min | Unknown | ⚠️ |
| [Diam](rules/diam/) | 2-4 | 20 min |  | ⚠️ |
| [Diamant](rules/diamant/) | 3-8 | 30 min | Alan R. Moon & Bruno Faidutti | ✅ |
| [Dice Forge](rules/dice-forge/) | 2-4 | 45 min | Régis Bonnessée | ✅ |
| [Dice Town](rules/dice-town/) | 2-5 | 45 min | Bruno Cathala & Ludovic Maublanc | ✅ |
| [Die Dracheninsel](rules/die-dracheninsel/) | 2-6 | 60 min |  | ✅ |
| [Die Macher](rules/die-macher/) | 3-5 | 240 min | Karl-Heinz Schmiel | ✅ |
| [Dimension](rules/dimension/) | 1-4 | 30 min | Lauge Luchau | ⚠️ |
| [Dipole](rules/dipole/) | 2 |  | Mark Steere | ⚠️ |
| [Dirtside II](rules/dirtside-ii/) | 2+ | 120-240 min | Jon Tuffley | ⚠️ |
| [Discworld: Ankh-Morpork](rules/discworld-ankh-morpork/) | 2-4 | 60 min | Martin Wallace | ❗ |
| [Distilled](rules/distilled/) | 1-5 | 60-90 min | Dave Beck | ✅ |
| [Dixit Journey](rules/dixit-journey/) | 3-8 | 30 min | Jean-Louis Roubira | ✅ |
| [Djambi](rules/djambi/) | 3-4 | 60 min | Jean Anesto | ⚠️ |
| [Dobutsu shogi](rules/d-butsu-sh-gi/) | 2 | 5-15 min |  | ⚠️ |
| [DOG](rules/dog/) | 2-6 | 45 min |  | ❗ |
| [Dominant Species](rules/dominant-species/) | 2-6 | 120-240 min | Chad Jensen | ✅ |
| [Domination](rules/domination/) | 2-4 |  | Sid Sackson | ⚠️ |
| [Don't Break the Ice](rules/don-t-break-the-ice/) | 2-4 | 10 min |  | ⚠️ |
| [Don't Drop the Soap](rules/don-t-drop-the-soap/) | 3-6 | 5-15 min |  | ⚠️ |
| [Don't Go to Jail](rules/don-t-go-to-jail/) | 2+ | 20-30 min |  | ⚠️ |
| [Don't Wake Daddy](rules/don-t-wake-daddy/) | 2-4 | 15 min |  | ⚠️ |
| [Doom: The Boardgame](rules/doom-the-boardgame/) | 2-4 | 120 min |  | ❗ |
| [Doomtown](rules/doomtown/) | 2-4 | 30-60 min |  | ❗ |
| [Dorfromantik: The Board Game](rules/dorfromantik-the-board-game/) | 1-6 | 30-60 min |  | ✅ |
| [Dorn](rules/dorn/) | 2-6 | 90-120 min | Jan Danek, Jiri Danek, Jan Drevikovsky, Filip Kozak, Jan Kozak, Krystof Kozak | ✅ |
| [Downfall](rules/downfall/) | 2 | 15 min |  | ⚠️ |
| [Dracula](rules/dracula/) | 2-4 | 30 min |  | ✅ |
| [Draftosaurus](rules/draftosaurus/) | 2-5 | 15 min | Antoine Bauza, Corentin Lebrat, Ludovic Maublanc, Théo Rivière | ✅ |
| [Dragon Dice](rules/dragon-dice/) | 2-4 | 60-120 min | Lester Smith | ✅ |
| [Dragon Eclipse](rules/dragon-eclipse/) | 1-2 | 120-150 min | Kamil Ciesla | ❗ |
| [Dragon Rage](rules/dragon-rage/) | 2 | 60-120 min | Lewis Pulsipher | ❗ |
| [Dragon's Breath](rules/dragon-s-breath/) | 2-4 | 10 min | Lena Burkhardt, Günter Burkhardt | ✅ |
| [DragonLance](rules/dragonlance/) | 2-6 | 60 min | Michael S. Dobson, Scott Haring, Warren Spector | ✅ |
| [DragonStrike](rules/dragonstrike/) | 2-6 | 60-90 min | Bruce Nesmith, Andria Hayday | ⚠️ |
| [Dragonwood](rules/dragonwood/) | 2-4 | 20 min | Darren Kisgen | ❗ |
| [Drako: Dragon & Dwarves](rules/drako-dragon-dwarves/) | 2 | 30 min | Adam Kaluza | ✅ |
| [Dreadnought](rules/dreadnought/) | 2 | 120-360 min | Jim Dunnigan | ⚠️ |
| [Dream Home](rules/dream-home/) | 2-4 | 30 min | Klemens Kalicki | ✅ |
| [Drop It](rules/drop-it/) | 2-4 | 20 min | Bernhard Lach, Uwe Rapp | ✅ |
| [Drunter und Drüber](rules/drunter-und-druber/) | 2-4 | 30-45 min | Klaus Teuber | ⚠️ |
| [duck! duck! Go!](rules/duck-duck-go/) | 2-4 | 20-40 min | Kevin G. Nunn | ❗ |
| [Duel in the Dark](rules/duel-in-the-dark/) | 2-8 | 60-90 min | Friedemann de Pedro | ✅ |
| [Dune](rules/dune/) | 2-6 | 120-180 min | Bill Eberle, Jack Kittredge, Peter Olotka | ❗ |
| [Dune: Imperium](rules/dune-imperium/) | 2-4 | 60-120 min | Paul Dennen | ✅ |
| [Dune: Imperium – Uprising](rules/dune-imperium-uprising/) | 1-6 | 60-120 min | Paul Dennen | ✅ |
| [Dungeon Fighter](rules/dungeon-fighter/) | 1-6 | 45-60 min | Lorenzo Silva, Lorenzo Tucci Sorrentino, Aureliano Buonfino | ✅ |
| [Dungeon Lords](rules/dungeon-lords/) | 2-4 | 90-120 min | Vlaada Chvatil | ❗ |
| [Dungeon Petz](rules/dungeon-petz/) | 2-4 | 90-120 min | Vlaada Chvatil | ✅ |
| [Dungeon Twister](rules/dungeon-twister/) | 2 | 60-90 min | Christophe Boelinger | ❗ |
| [Dungeon!](rules/dungeon/) | 1-8 | 30-60 min |  | ✅ |
| [DungeonQuest](rules/dungeonquest/) | 1-4 | 60-90 min | Jakob Bonds, Dan Glimne | ❗ |
| [Dungeons & Dragons Computer Labyrinth Game](rules/dungeons-dragons-computer-labyrinth-game/) | 1-2 | 30-45 min | Uncredited (Mattel Electronics) | ✅ |
| [Dungeons & Dragons: Castle Ravenloft Board Game](rules/dungeons-dragons-castle-ravenloft-board-game/) | 1-5 | 60 minutes | Bill Slavicsek, Mike Mearls, Peter Lee | ❗ |
| [Dungeons & Dragons: The Legend of Drizzt Board Game](rules/dungeons-dragons-the-legend-of-drizzt-board-game/) | 1-5 | 60 min | Peter Lee | ❗ |
| [Duplik](rules/duplik/) | 3-10 | 45 min | William Jacobson, Amanda Kohout | ⚠️ |
| [Dust](rules/dust/) | 2-6 | 120-180 min | Paolo Parente, Roberto Di Meglio, Marco Maggi, Francesco Nepitello | ❗ |
| [DVONN](rules/dvonn/) | 2 | 30 min | Kris Burm | ✅ |
| [Dweebies](rules/dweebies/) | 2-6 | 20 min | Tim Roediger | ✅ |
| [Dynasty League Baseball](rules/dynasty-league-baseball/) | 1-2 | 60-120 min | Michael Cieslinski | ✅ |

### E

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Earth](rules/earth/) | 1-5 | 45-90 min | Maxime Tardif | ⚠️ |
| [Earth Reborn](rules/earth-reborn/) | 2-4 | 120-180 min | Christophe Boelinger | ✅ |
| [EastFront: The War in Russia 1941-45](rules/eastfront-the-war-in-russia-1941-45/) | 2 | 120-480 min | Tom Dalgliesh, Craig Besinque | ⚠️ |
| [Easy Money](rules/easy-money/) | 2-4 | 60-90 min | Uncredited | ⚠️ |
| [Eclipse](rules/eclipse/) | 2-6 | 120-240 min | Touko Tahkokallio | ❗ |
| [Egghead](rules/egghead/) | 2-6 | 30 min | Uncredited | ⚠️ |
| [Egizia](rules/egizia/) | 2-4 | 90 min | Virginio Gigli, Flaminia Brasini, Stefano Luperto, Antonio Tinto | ❗ |
| [Eight-Minute Empire](rules/eight-minute-empire/) | 2-5 | 8-20 min | Ryan Laukat | ✅ |
| [Eila and Something Shiny](rules/eila-and-something-shiny/) | 1 | 30-60 min | Aron Murch, JonGo | ✅ |
| [Eile mit Weile](rules/eile-mit-weile/) | 2-4 | 30-60 min | Traditional | ⚠️ |
| [EinStein wurfelt nicht!](rules/einstein-wurfelt-nicht/) | 2 | 15-30 min | Ingo Althofer | ⚠️ |
| [El Capitan](rules/el-capit-n/) | 2-5 | 60-120 min | Wolfgang Kramer, Horst-Rainer Rösner | ✅ |
| [El Grande](rules/el-grande/) | 2-5 | 120 min | Wolfgang Kramer, Richard Ulrich | ❗ |
| [Elasund: The First City](rules/elasund-the-first-city/) | 2-4 | 60-90 min | Klaus Teuber | ✅ |
| [Elder Sign](rules/elder-sign/) | 1-8 | 60-120 min | Richard Launius, Kevin Wilson | ❗ |
| [Eldritch Horror](rules/eldritch-horror/) | 1-8 | 120-240 min | Corey Konieczka, Nikki Valens | ✅ |
| [Electronic Dream Phone](rules/electronic-dream-phone/) | 1-4 | 30 min | Uncredited | ⚠️ |
| [Elefun](rules/elefun/) | 1-3 | 10 min | Uncredited | ⚠️ |
| [Elfenland](rules/elfenland/) | 2-6 | 60 min | Alan R. Moon | ❗ |
| [Elric](rules/elric/) | 2-4 | 120-240 min | Greg Stafford | ⚠️ |
| [Elysium](rules/elysium/) | 2-4 | 60 min | Matthew Dunstan, Brett J. Gilbert | ✅ |
| [Emergo](rules/emergo/) | 2 | 30-60 min | Christian Freeling, Ed van Zon | ⚠️ |
| [Eminent Domain](rules/eminent-domain/) | 2-4 | 45 min | Seth Jaffee | ❗ |
| [Empire Builder](rules/empire-builder/) | 2-6 | 180 min | Darwin Bromley, Bill Fawcett | ✅ |
| [Empires in Arms](rules/empires-in-arms/) | 2-7 | 200-300+ hours | Harry Rowland, Greg Pinder | ⚠️ |
| [Empires of the Middle Ages](rules/empires-of-the-middle-ages/) | 1-6 | 120-360 min | John Young | ⚠️ |
| [Empires: Age of Discovery](rules/empires-age-of-discovery/) | 2-5 | 120-180 min | Glenn Drover | ❗ |
| [Enchanted Forest](rules/enchanted-forest/) | 2-6 | 30-60 min | Alex Randolph, Michel Matschoss | ⚠️ |
| [Encore](rules/encore/) | 3+ | 30-60 min | Uncredited | ⚠️ |
| [Endeavor: Deep Sea](rules/endeavor-deep-sea/) | 1-4 | 80 min | Carl de Visser, Jarratt Gray | ❗ |
| [Engine, Engine No. 9](rules/engine-engine-no-9/) | 2-4 | 15-20 min | Haim Shafir | ⚠️ |
| [Entdecker: Exploring New Horizons](rules/entdecker-exploring-new-horizons/) | 2-4 | 60 min | Klaus Teuber | ❗ |
| [Entropy](rules/entropy/) | 2 | 30 min | Eric Solomon | ✅ |
| [Epic Spell Wars of the Battle Wizards: Duel at Mt. Skullzfyre](rules/epic-spell-wars-of-the-battle-wizards-duel-at-mt-skullzfyre/) | 2-6 | 30 min | Cory Jones, Rob Heinsoo | ⚠️ |
| [Epigo](rules/epigo/) | 2 | 15-30 min | Chris Gosselin, Chris Kreuter | ⚠️ |
| [Equate](rules/equate/) | 2-4 | 45 min | Leroy J. Martin | ✅ |
| [Escalado](rules/escalado/) | 2-6 | 30-45 min | Uncredited | ⚠️ |
| [Escalation!](rules/escalation/) | 2-6 | 5-10 min | Reiner Knizia | ❗ |
| [Escape from Colditz](rules/escape-from-colditz/) | 2-6 | 120-180 min | Bob Brechin, Brian Degas, Major P.R. Reid | ✅ |
| [Escape from New York](rules/escape-from-new-york/) | 1-4 | 60-90 min | Steve Winter | ⚠️ |
| [Escape from the Hidden Castle](rules/escape-from-the-hidden-castle/) | 2-8 | 30 min | Wolfgang Kramer | ✅ |
| [Eselsbrucke](rules/eselsbrucke/) | 3-12 | 30-45 min | Stefan Dorra, Ralf zur Linde | ⚠️ |
| [Espresso Doppio](rules/espresso-doppio/) | 2-4 | 20-30 min | Walter Obert | ⚠️ |
| [Ethnos](rules/ethnos/) | 2-6 | 45-60 min | Paolo Mori | ❗ |
| [Europa 1945-2030](rules/europa-1945-2030/) | 3-6 | 120-180 min | Léonidas Kalogeropoulos | ❗ |
| [Euthia: Torment of Resurrection](rules/euthia-torment-of-resurrection/) | 1-4 | 60-180 min | Ondrej Sova | ⚠️ |
| [Evenfall](rules/evenfall/) | 1-4 | 60-120 min | Stefano Di Silvio | ❗ |
| [Evergreen](rules/evergreen/) | 1-4 | 45-60 min | Hjalmar Hach | ❗ |
| [Evo](rules/evo/) | 3-5 | 60-90 min | Philippe Keyaerts | ❗ |
| [Exit: The Game – Dead Man on the Orient Express](rules/exit-the-game-dead-man-on-the-orient-express/) | 1-4 | 45-90 min | Inka Brand, Markus Brand | ✅ |
| [Exit: The Game – The Abandoned Cabin](rules/exit-the-game-the-abandoned-cabin/) | 1-6 | 45-90 min | Inka Brand, Markus Brand | ✅ |
| [Exit: The Game – The Forbidden Castle](rules/exit-the-game-the-forbidden-castle/) | 1-4 | 45-90 min | Inka Brand, Markus Brand | ✅ |
| [Exit: The Game – The Forgotten Island](rules/exit-the-game-the-forgotten-island/) | 1-4 | 45-90 min | Inka Brand, Markus Brand | ✅ |
| [Exit: The Game – The Mysterious Museum](rules/exit-the-game-the-mysterious-museum/) | 1-4 | 45-90 min | Inka Brand, Markus Brand | ❗ |
| [Exit: The Game – The Pharaoh's Tomb](rules/exit-the-game-the-pharaoh-s-tomb/) | 1-6 | 45-90 min | Inka Brand, Markus Brand | ✅ |
| [Exit: The Game – The Polar Station](rules/exit-the-game-the-polar-station/) | 1-4 | 45-90 min | Inka Brand, Markus Brand | ❗ |
| [Exit: The Game – The Secret Lab](rules/exit-the-game-the-secret-lab/) | 1-6 | 45-90 min | Inka Brand, Markus Brand | ✅ |
| [Exit: The Game – The Sunken Treasure](rules/exit-the-game-the-sunken-treasure/) | 1-4 | 45-90 min | Inka Brand, Markus Brand | ❗ |
| [Eye Know](rules/eye-know/) | 2+ | 30 min | Uncredited | ❗ |
| [Ezra and Nehemiah](rules/ezra-and-nehemiah/) | 1-4 | 90-120 min | Shem Phillips, S J Macdonald | ✅ |

### F

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [FAB: The Bulge](rules/fab-the-bulge/) | 2 | 120-480 min | Rick Young | ❗ |
| [Fabulantica](rules/fabulantica/) | 2-5 | 20-30 min | Marco Teubner | ❗ |
| [Factory Fun](rules/factory-fun/) | 2-5 | 30-60 min | Corné van Moorsel | ⚠️ |
| [Factory Funner](rules/factory-funner/) | 1-6 | 30 min | Corné van Moorsel | ✅ |
| [Falling](rules/falling/) | 4-8 | 5 min | James Ernest | ⚠️ |
| [Falling Sky: The Gallic Revolt Against Caesar](rules/falling-sky-the-gallic-revolt-against-caesar/) | 1-4 | 180-360 min | Andrew Ruhnke, Volko Ruhnke | ❗ |
| [Famiglia](rules/famiglia/) | 2 | 30 min | Friedemann Friese | ✅ |
| [Fanorona](rules/fanorona/) | 2 | 30-45 min | Traditional | ⚠️ |
| [Fast Flowing Forest Fellers](rules/fast-flowing-forest-fellers/) | 2-5 | 30 min | Friedemann Friese | ✅ |
| [Fast Food Franchise](rules/fast-food-franchise/) | 2-4 | 90-120 min | Tom McMurchie | ❗ |
| [Fauna](rules/fauna/) | 2-6 | 45-60 min | Friedemann Friese | ✅ |
| [Fealty](rules/fealty/) | 2-4 | 30 min | R. Eric Reuss | ⚠️ |
| [Fearsome Floors](rules/fearsome-floors/) | 2-7 | 60 min | Friedemann Friese | ❗ |
| [Federation](rules/federation/) | 2-4 | 90-120 min | Dimitri Perrier, Matthieu Verdier | ❗ |
| [Federation and Empire](rules/federation-and-empire/) | 2-6 | 180-720 min | Stephen V. Cole | ⚠️ |
| [Federation Commander](rules/federation-commander/) | 2+ | 60-120 min | Stephen V. Cole | ❗ |
| [Feed the Kraken](rules/feed-the-kraken/) | 5-11 | 60-90 min | Hans Lemurson, Maikel Cheney, Carlos Munn | ⚠️ |
| [Felicity: The Cat in the Sack](rules/felicity-the-cat-in-the-sack/) | 3-5 | 20-30 min | Friedemann Friese | ✅ |
| [Felli](rules/felli/) | 2 | 10-20 min | Traditional | ⚠️ |
| [Feudum](rules/feudum/) | 2-5 | 120-180 min | Mark K. Swanson | ❗ |
| [Fief: France 1429](rules/fief-france-1429/) | 3-6 | 120-240 min | Philippe Mouchebeuf | ❗ |
| [Field Commander: Rommel](rules/field-commander-rommel/) | 1 | 120 min | Dan Verssen | ⚠️ |
| [Fields of Action](rules/fields-of-action/) | 2 | 30-45 min | Sid Sackson | ❗ |
| [Fields of Arle](rules/fields-of-arle/) | 1-2 | 60-120 min | Uwe Rosenberg | ❗ |
| [Fields of Fire](rules/fields-of-fire/) | 1 | 60-360 min | Ben Hull | ❗ |
| [Fiesta de los Muertos](rules/fiesta-de-los-muertos/) | 4-8 | 15-20 min | Antonin Boccara | ⚠️ |
| [Fight in the Skies](rules/fight-in-the-skies/) | 2-12 | 60-120 min | Mike Carr | ❗ |
| [Fighting Formations: Grossdeutschland Motorized Infantry Division](rules/fighting-formations-grossdeutschland-motorized-infantry-division/) | 2 | 60-360 min | Chad Jensen | ❗ |
| [Finca](rules/finca/) | 2-4 | 45 min | Ralf zur Linde, Wolfgang Sentker | ⚠️ |
| [Finis ton Assiette](rules/finis-ton-assiette/) | 2-4 | 15 min | Pierre-Nicolas Lapointe | ⚠️ |
| [Finspan](rules/finspan/) | 1-5 | 45-60 min | David Gordon, Michael O'Connell | ✅ |
| [Fire and Ice](rules/fire-and-ice/) | 2 | 20-30 min | Jens-Peter Schliemann | ✅ |
| [Fire and Steel](rules/fire-and-steel/) | 2+ | 120-240 min | Frank Chadwick | ⚠️ |
| [Fire in the Lake](rules/fire-in-the-lake/) | 1-4 | 120-360 min | Mark Herman, Volko Ruhnke | ❗ |
| [Fire in the Sky: The Great Pacific War 1941-1945](rules/fire-in-the-sky-the-great-pacific-war-1941-1945/) | 2 | 120-240 min | Yasushi Nakaguro | ✅ |
| [Fireball Island](rules/fireball-island/) | 2-4 | 30 min | Chuck Kennedy | ⚠️ |
| [First Orchard](rules/first-orchard/) | 1-4 | 10 min | Anneliese Farkaschovsky | ⚠️ |
| [FITS](rules/fits/) | 1-4 | 30 min | Reiner Knizia | ⚠️ |
| [Five Tribes: The Djinns of Naqala](rules/five-tribes-the-djinns-of-naqala/) | 2-4 | 40-80 min | Bruno Cathala | ❗ |
| [Five-Field Kono](rules/five-field-kono/) | 2 | 10 min | Traditional | ⚠️ |
| [Fjords](rules/fjords/) | 2-4 | 30-45 min | Franz-Benno Delonge | ✅ |
| [Flamecraft](rules/flamecraft/) | 1-5 | 60 min | Manny Vega | ❗ |
| [Flamme Rouge](rules/flamme-rouge/) | 2-4 | 30-45 min | Asger Harding Granerud | ✅ |
| [Flash Point: Fire Rescue](rules/flash-point-fire-rescue/) | 2-6 | 45 min | Kevin Lanzing | ❗ |
| [Flashback: Zombie Kidz](rules/flashback-zombie-kidz/) | 1-4 | 30 min | Baptiste Derrez, Marc-Antoine Doyon | ✅ |
| [Flintloque](rules/flintloque/) | 2+ | 120 min | Gavin Syme, Mike White | ✅ |
| [FlipToons](rules/fliptoons/) | 1-4 | 15-30 min | Jordy Adan, Renato Simões | ✅ |
| [Focus](rules/focus/) | 2-4 | 30 min | Sid Sackson | ✅ |
| [Fog of Love](rules/fog-of-love/) | 2 | 60-120 min | Jacob Jaskov | ❗ |
| [Food Chain Magnate](rules/food-chain-magnate/) | 2-5 | 120-240 min | Jeroen Doumen, Joris Wiersinga | ✅ |
| [For a Crown](rules/for-a-crown/) | 2-5 | 30 min | Maxime Rambourg | ✅ |
| [For Sale](rules/for-sale/) | 3-6 | 30 min | Stefan Dorra | ✅ |
| [Forbidden Bridge](rules/forbidden-bridge/) | 2-4 | 30 min | Uncredited | ⚠️ |
| [Forbidden Desert](rules/forbidden-desert/) | 2-5 | 45 min | Matt Leacock | ✅ |
| [Forbidden Island](rules/forbidden-island/) | 2-4 | 30 min | Matt Leacock | ✅ |
| [Forbidden Sky](rules/forbidden-sky/) | 2-5 | 60 min | Matt Leacock | ❗ |
| [Forgotten Waters](rules/forgotten-waters/) | 3-7 | 120-240 min | Isaac Vega, J. Arthur Ellis, Mr. Bistro | ✅ |
| [Formula 1](rules/formula-1/) | 2-6 | 45 min | Uncredited | ⚠️ |
| [Formula D](rules/formula-d/) | 2-10 | 60 min | Laurent Lavaur, Eric Randall | ✅ |
| [Fort](rules/fort/) | 2-4 | 20-40 min | Grant Rodiek | ❗ |
| [Fortress America](rules/fortress-america/) | 2-4 | 120-180 min | Michael Gray | ✅ |
| [Foundations of Rome](rules/foundations-of-rome/) | 2-4 | 60-90 min | Emerson Matsuuchi | ⚠️ |
| [Free Parking](rules/free-parking/) | 2-4 | 30 min | Uncredited | ⚠️ |
| [Free Willy Game](rules/free-willy-game/) | 2-4 | 20 min | Uncredited | ⚠️ |
| [Freedom: The Underground Railroad](rules/freedom-the-underground-railroad/) | 1-4 | 60-120 min | Brian Mayer | ✅ |
| [Fresco](rules/fresco/) | 2-4 | 60 min | Marco Ruskowski, Marcel Susselbeck, Wolfgang Panning | ✅ |
| [Friedrich](rules/friedrich/) | 3-4 | 180-240 min | Richard Sivel | ✅ |
| [Friends Trivia Game](rules/friends-trivia-game/) | 2-6 | 30 min | Uncredited | ⚠️ |
| [Fromage](rules/fromage/) | 1-4 | 40 min | Ben Rosset & Matthew O'Malley | ✅ |
| [Frosthaven](rules/frosthaven/) | 1-4 | 30-120 min | Isaac Childres | ✅ |
| [Fruit Spy](rules/fruit-spy/) | 3-5 | 20 min | Reinhard Staupe | ⚠️ |
| [Fruttirelli](rules/fruttirelli/) | 2-4 | 20 min | Uncredited | ⚠️ |
| [Fujian Trader](rules/fujian-trader/) | 2-4 | 60-120 min | Patrick Rosendaal | ⚠️ |
| [Full Metal Planete](rules/full-metal-planete/) | 2-4 | 90-180 min | Gérard Delfanti, Gérard Mathieu, Pascal Trigaux | ⚠️ |
| [Fun Facts](rules/fun-facts/) | 4-8 | 30 min | Kasper Lapp | ⚠️ |
| [Fun House](rules/fun-house/) | 2-4 | 30 min | Uncredited | ❗ |
| [Funny Bunny](rules/funny-bunny/) | 2-4 | 20 min | Reiner Knizia | ⚠️ |
| [Funny Friends](rules/funny-friends/) | 2-6 | 60-90 min | Friedemann Friese | ⚠️ |
| [Fury in the West](rules/fury-in-the-west/) | 2 | 120-240 min | Stephen Peek | ❗ |
| [Fury of Dracula (Third Edition)](rules/fury-of-dracula-third-edition/) | 2-5 | 120-180 min | Stephen Hand, Frank Brooks | ✅ |

### G

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [G.O.O.T.M.U.](rules/gootmu/) | 2-6 | 30-60 min | Andrew Mayfield | ⚠️ |
| [Gaia Project](rules/gaia-project/) | 1-4 | 60-150 min | Helge Ostertag, Jens Drogemuller | ✅ |
| [Galacta: Star Commandos](rules/galacta-star-commandos/) | 2 | 60-120 min | Uncredited | ❗ |
| [Galaxy Trucker](rules/galaxy-trucker/) | 2-4 | 60-80 min | Vlaada Chvatil | ✅ |
| [Gambit 7](rules/gambit-7/) | 3-7 | 30 min | Uncredited | ⚠️ |
| [Gambit Royale](rules/gambit-royale/) | 2-6 | 45-60 min | Lutz Stepponat | ❗ |
| [Gambler](rules/gambler/) | 2-6 | 60 min | Uncredited | ⚠️ |
| [Game For Fame](rules/game-for-fame/) | 4-16 | 45-60 min | Uncredited | ⚠️ |
| [Game of the Amazons](rules/game-of-the-amazons/) | 2 | 30-60 min | Walter Zamkauskas | ⚠️ |
| [Game of the Generals](rules/game-of-the-generals/) | 2 | 20-30 min | Sofronio H. Pasola Jr. | ⚠️ |
| [Game of the Goose](rules/game-of-the-goose/) | 2-6 | 30 min | Uncredited | ⚠️ |
| [Game of Thrones Risk](rules/game-of-thrones-risk/) | 2-7 | 120-180 min | Rob Daviau | ⚠️ |
| [Gammarauders](rules/gammarauders/) | 2-6 | 90 min | Jeff Grubb | ⚠️ |
| [Gang of Four](rules/gang-of-four/) | 3-4 | 45-60 min | Lee F. Yih | ✅ |
| [Gangsters](rules/gangsters/) | 2-5 | 120 min | Adrian Kuhn | ⚠️ |
| [Garcon](rules/garcon/) | 2-5 | 30-45 min | Uncredited | ⚠️ |
| [Garden Party](rules/garden-party/) | 2-6 | 30-45 min | Uncredited | ⚠️ |
| [Gazala: The Cauldron](rules/cauldron-battle-of-gazala-may-1942/) | 2 | 3.5-7 hours | Revolution Games | ✅ |
| [Gears of War: The Board Game](rules/gears-of-war-the-board-game/) | 1-4 | 60-180 min | Corey Konieczka | ❗ |
| [Genial Spezial](rules/genial-spezial/) | 2-4 | 45 min | Reiner Knizia | ⚠️ |
| [Genoa](rules/genoa/) | 2-5 | 60-120 min | Rüdiger Dorn | ✅ |
| [Geoprimo](rules/geoprimo/) | 2-4 | 20 min | Günter Burkhardt | ⚠️ |
| [Germany: Find Minden](rules/germany-find-minden/) | 2-6 | 45 min | Günter Burkhardt | ⚠️ |
| [Gespensterburg](rules/gespensterburg/) | 2-4 | 30 min | Uncredited | ⚠️ |
| [Get Bit!](rules/get-bit/) | 2-6 | 10-20 min | Dave Chalker | ✅ |
| [Gheos](rules/gheos/) | 2-4 | 45 min | René Wiersma | ⚠️ |
| [Ghettopoly](rules/ghettopoly/) | 2-6 | 60-120 min | David Chang | ❗ |
| [Ghost Adventure](rules/ghost-adventure/) | 1-4 | 30 min | Wlad Watine | ✅ |
| [Ghost Fightin' Treasure Hunters](rules/ghost-fightin-treasure-hunters/) | 2-4 | 30 min | Brian Yu | ✅ |
| [Ghost Stories](rules/ghost-stories/) | 1-4 | 60 min | Antoine Bauza | ✅ |
| [Ghosts](rules/ghosts/) | 2-6 | 20 min |  | ✅ |
| [Ghoulash: The Last Game on Earth](rules/ghoulash-the-last-game-on-earth/) | 2 | 30 min | Jon Richmond | ⚠️ |
| [Gift Trap](rules/gift-trap/) | 4-8 | 30-60 min |  | ✅ |
| [Gigamons](rules/gigamons/) | 2-4 | 15 min | Johann Rüttinger, Michael Rüttinger | ⚠️ |
| [Giganten](rules/giganten/) | 2 | 30-45 min | Herbert Pinthus | ❗ |
| [GiocaGoal](rules/giocagoal/) | 2 | 30-60 min | Uncredited | ⚠️ |
| [GIPF](rules/gipf/) | 2 | 30 min | Kris Burm | ✅ |
| [Gipsy King](rules/gipsy-king/) | 2-5 | 30 min | Corné van Moorsel | ⚠️ |
| [Girl Talk](rules/girl-talk/) | 2-10 | 30-60 min | Catherine Rondeau | ⚠️ |
| [Giro Galoppo](rules/giro-galoppo/) | 2-5 | 20 min | Jürgen P.K. Grunau | ✅ |
| [Give Me the Brain!](rules/give-me-the-brain/) | 3-8 | 30 min | James Ernest | ⚠️ |
| [Gladiator](rules/gladiator/) | 2 | 60-120 min | Michael E. Matheny | ❗ |
| [Glen More](rules/glen-more/) | 2-5 | 60-80 min | Matthias Cramer | ⚠️ |
| [Glik](rules/glik/) | 2-4 | 20-30 min | Uncredited | ⚠️ |
| [Globalissimo](rules/globalissimo/) | 2-6 | 45 min | Günter Burkhardt | ⚠️ |
| [Globbo!](rules/globbo/) | 2 | 30-60 min | Steve Jackson | ⚠️ |
| [Gloomhaven](rules/gloomhaven/) | 1-4 | 60-120 min | Isaac Childres | ✅ |
| [Gloomhaven: Jaws of the Lion](rules/gloomhaven-jaws-of-the-lion/) | 1-4 | 30-120 min | Isaac Childres | ✅ |
| [Glory to Rome](rules/glory-to-rome/) | 2-5 | 60 min | Carl Chudyk | ❗ |
| [Go Cuckoo!](rules/go-cuckoo/) | 2-5 | 15 min | Josep M. Allue, Viktor Bautista i Roca | ⚠️ |
| [Go for Broke!](rules/go-for-broke/) | 2-5 | 30 min |  | ⚠️ |
| [Go Gecko Go!](rules/go-gecko-go/) | 2-4 | 20 min | Jurgen Adams | ⚠️ |
| [Go Nuts!](rules/go-nuts/) | 2-5 | 15 min | Garrett J. Donner, Michael S. Steer | ⚠️ |
| [Go to the Head of the Class](rules/go-to-the-head-of-the-class/) | 2-6 | 30-60 min |  | ⚠️ |
| [Goa](rules/goa/) | 2-4 | 90 min | Rudiger Dorn | ❗ |
| [Goblins Drool, Fairies Rule!](rules/goblins-drool-fairies-rule/) | 1-4 | 10-15 min | David Luis Sanhueza | ✅ |
| [Godforsaken Scavengers](rules/godforsaken-scavengers/) | 1-6 | 30 min | Roman Hladik | ⚠️ |
| [Godzilla Game](rules/godzilla-game/) | 2-4 | 45 min |  | ❗ |
| [Golan](rules/golan/) | 2 | 120-180 min | Frank Davis | ⚠️ |
| [Gold am Orinoko](rules/gold-am-orinoko/) | 2-4 | 15-20 min | Bernhard Weber | ⚠️ |
| [Gold Mine](rules/gold-mine/) | 2-6 | 30-60 min |  | ❗ |
| [Golden Horn](rules/golden-horn/) | 2-4 | 45 min | Leo Colovini | ⚠️ |
| [Goldland](rules/goldland/) | 2-5 | 60-90 min | Doris Matthaus, Frank Nestel | ⚠️ |
| [Gorkamorka](rules/gorkamorka/) | 2+ | 60-120 min | Rick Priestley, Andy Chambers, Gavin Thorpe | ❗ |
| [Goth: The Game of Horror Trivia](rules/goth-the-game-of-horror-trivia/) | 2-6 | 45-90 min | Joe Lasheras, Chris McNutt | ⚠️ |
| [Gother Than Thou](rules/gother-than-thou/) | 3-5 | 30 min | Jared A. Sorensen | ⚠️ |
| [Gothic Checkers](rules/gothic-checkers/) | 2 | 20-40 min |  | ⚠️ |
| [Gounki](rules/gounki/) | 2 | 10-30 min | Christophe Malavasi | ✅ |
| [Granada: The Fall of Moslem Spain](rules/granada-the-fall-of-moslem-spain/) | 2 | 120-180 min | Robert Markham | ❗ |
| [Grand Austria Hotel](rules/grand-austria-hotel/) | 2-4 | 60-120 min | Simone Luciani, Virginio Gigli | ❗ |
| [Grav-Ball](rules/grav-ball/) | 2 | 60-90 min | Jordan Weisman | ⚠️ |
| [Grave Robbers from Outer Space](rules/grave-robbers-from-outer-space/) | 2-6 | 30-60 min | Stephen Tassie | ⚠️ |
| [Gravwell: Escape from the 9th Dimension](rules/gravwell-escape-from-the-9th-dimension/) | 2-4 | 20-35 min | Corey Young | ✅ |
| [Great Western Trail](rules/great-western-trail/) | 2-4 | 75-150 min | Alexander Pfister | ✅ |
| [Green Ghost](rules/green-ghost/) | 2-4 | 30 min |  | ⚠️ |
| [Greyhawk Adventures: Wars](rules/greyhawk-wars/) | 2-6 | 120-180 min | David 'Zeb' Cook | ⚠️ |
| [GridIron Master](rules/gridiron-master/) | 2 | 60-120 min | Paul Morin, Jordan Sampson | ❗ |
| [Gridlock](rules/gridlock/) | 2-4 | 30-45 min | Andrew Looney | ❗ |
| [Grimoire](rules/grimoire/) | 2-5 | 30 min | Hayato Kisaragi | ⚠️ |
| [Grind](rules/grind/) | 2 | 60 min | Michael Faciane | ❗ |
| [Guardians](rules/guardians/) | 2+ | 60-90 min | Keith Parkinson, Luke Peterschmidt | ⚠️ |
| [Guatemala Cafe](rules/guatemala-caf/) | 2-4 | 30 min |  | ❗ |
| [Guerilla](rules/guerilla/) | 2 | 120-180 min | Dennis Shortridge | ⚠️ |
| [Guess Who?](rules/guess-who/) | 2 | 15 min |  | ⚠️ |
| [Guesstures](rules/guesstures/) | 4+ | 30 min |  | ⚠️ |
| [Guild Ball](rules/guild-ball/) | 2 | 60-90 min | Mat Hart, Richard Loxam | ❗ |
| [Gulf Strike](rules/gulf-strike/) | 2 | 120-360 min | Mark Herman | ⚠️ |
| [Gumball Rally](rules/gumball-rally/) | 3-8 | 10-15 min | Ted Cheatham | ⚠️ |
| [Gumshoe](rules/gumshoe/) | 1-4 | 60-120 min |  | ✅ |
| [Gunfight in the Valley of Tears, October 9, 1973](rules/gunfight-in-the-valley-of-tears-october-9-1973/) | 2 | 120-240 min | Perry Moore | ⚠️ |
| [Gute Freunde](rules/gute-freunde/) | 2-4 | 20 min | Virginia Charves | ⚠️ |
| [Gwyddbwyll](rules/gwyddbwyll/) | 2 | 30-60 min |  | ⚠️ |

### H

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Habana Taxi](rules/habana-taxi/) | 2-4 | 45-60 min | Roberto Fraga | ❗ |
| [Hacienda](rules/hacienda/) | 2-5 | 45-60 min | Wolfgang Kramer | ❗ |
| [Haggis](rules/haggis/) | 2-3 | 30-45 min | Sean Ross | ✅ |
| [Hallo Dachs!](rules/hallo-dachs/) | 2-4 | 20-30 min | Klaus Teuber | ⚠️ |
| [Hamburgum](rules/hamburgum/) | 1-5 | 75-150 min | Stefan Feld | ✅ |
| [Hammer of the Scots](rules/hammer-of-the-scots/) | 2 | 120-240 min | Jerry Taylor, Tom Dalgliesh | ✅ |
| [Hannibal: Rome vs. Carthage](rules/hannibal-rome-vs-carthage/) | 2 | 120-240 min | Mark Simonitch | ❗ |
| [Hansa Teutonica](rules/hansa-teutonica/) | 2-5 | 45-90 min | Andreas Steding | ❗ |
| [Happy City](rules/happy-city/) | 2-5 | 20-30 min | Toshiki Sato, Airu Sato | ✅ |
| [Hare and Tortoise](rules/hare-and-tortoise/) | 2-5 | 30-60 min | Iello | ❗ |
| [Harmonies](rules/harmonies/) | 1-4 | 30 min | Johan Benvenuto | ✅ |
| [Havana](rules/havana/) | 2-4 | 30-45 min | Reinhard Staupe | ✅ |
| [Hawaii](rules/hawaii/) | 2-5 | 60-90 min | Gregory Daigle | ✅ |
| [Headache](rules/headache/) | 2-4 | 15-30 min |  | ⚠️ |
| [Heat: Pedal to the Metal](rules/heat-pedal-to-the-metal/) | 1-6 | 60 min | Asger Harding Granerud, Daniel Skjold Pedersen | ✅ |
| [Heaven & Ale](rules/heaven-ale/) | 2-4 | 60-90 min | Andreas Schmidt, Michael Kiesling | ✅ |
| [Hecatomb](rules/hecatomb/) | 2-4 | 30-60 min | Wizards of the Coast | ✅ |
| [Hedgehog Roll](rules/hedgehog-roll/) | 1-4 | 15-20 min | Urtis Sulinskas | ✅ |
| [Hellapagos](rules/hellapagos/) | 3-12 | 20 min | Laurence Gamelin, Philippe Gamelin | ✅ |
| [Helsinki](rules/helsinki/) | 2-4 | 45 min | Daniel Skjold Pedersen, Asger Harding Granerud | ✅ |
| [Here I Stand](rules/here-i-stand/) | 2-6 | 180-360 min | Ed Beach | ❗ |
| [Here to Slay](rules/here-to-slay/) | 2-6 | 30-60 min | Ramy Badie | ⚠️ |
| [Heroes of Normandie](rules/heroes-of-normandie/) | 2 | 30-60 min | Yann, Clem | ❗ |
| [Heroica: Castle Fortaan](rules/heroica-fortaan/) | 2-4 | 10-20 min | LEGO | ✅ |
| [HeroQuest](rules/heroquest/) | 2-5 | 60-90 min |  | ⚠️ |
| [Heroscape Marvel: The Conflict Begins](rules/heroscape-marvel-the-conflict-begins/) | 2 | 30-60 min | Craig Van Ness, Rob Daviau, Stephen Baker | ⚠️ |
| [Heroscape Master Set: Swarm of the Marro](rules/heroscape-master-set-swarm-of-the-marro/) | 2+ | 60-120 min | Craig Van Ness, Rob Daviau, Stephen Baker | ⚠️ |
| [Hexagonal Chess](rules/hexagonal-chess/) | 2 | 30-60 min | Wladyslaw Glinski | ⚠️ |
| [Hey Pa! There's a Goat on the Roof](rules/hey-pa-there-s-a-goat-on-the-roof/) | 2-6 | 30 min |  | ❗ |
| [Hey, That's My Fish!](rules/hey-thats-my-fish/) | 2-4 | 20 min | Günter Cornett, Alvydas Jakeliunas | ✅ |
| [Hide the Kids!](rules/hide-the-kids/) | 2-5 | 15 min |  | ✅ |
| [High Frontier](rules/high-frontier/) | 2-5 | 180 min | Phil Eklund | ⚠️ |
| [High Spirits with Calvin and the Colonel](rules/high-spirits-with-calvin-and-the-colonel/) | 2-4 | 30 min | Sid Sackson | ❗ |
| [Highly Suspect](rules/highly-suspect/) | 2-4 | 30 min | Uncredited | ⚠️ |
| [Himalaya](rules/himalaya/) | 3-4 | 60-90 min | Régis Bonnessée | ⚠️ |
| [Hippos & Crocodiles](rules/hippos-crocodiles/) | 2 | 10 min | Nestor Romeral Andres | ⚠️ |
| [Historical Mystery: Bets are Made](rules/historical-mystery-bets-are-made/) | 1-4 | 60-90 min | Mikhail Rozanov | ⚠️ |
| [Historical Mystery: Death at the Ball](rules/historical-mystery-death-at-the-ball/) | 1-4 | 60-90 min | Mikhail Rozanov | ⚠️ |
| [Historical Mystery: Disappearance in the Sky](rules/historical-mystery-disappearance-in-the-sky/) | 1-4 | 60-90 min | Mikhail Rozanov | ⚠️ |
| [Historical Mystery: The Witch](rules/historical-mystery-the-witch/) | 1-4 | 60-90 min | Mikhail Rozanov | ⚠️ |
| [Historical Mystery: Treasures of the Galleon](rules/historical-mystery-treasures-of-the-galleon/) | 1-4 | 60-90 min | Mikhail Rozanov | ❗ |
| [History of the World](rules/history-of-the-world/) | 3-6 | 120-180 min | Steve Kendall, Phil Kendall, Gary Dicken | ✅ |
| [Hitler's Last Gamble](rules/hitler-s-last-gamble/) | 2 | 240 min | Danny S. Parker | ⚠️ |
| [Hitler's War](rules/hitler-s-war/) | 2-3 | 180 min | John Prados | ❗ |
| [HitStory](rules/hitstory/) | 2-6 | 45 min | Uncredited | ⚠️ |
| [Hoity Toity](rules/hoity-toity/) | 2-6 | 45 min | Klaus Teuber | ⚠️ |
| [Holy War](rules/holy-war/) | 2 | 60 min | Lynn Willis | ⚠️ |
| [Homesteaders](rules/homesteaders/) | 2-4 | 90 min | Alex Rockwell | ✅ |
| [Hopse Frosch](rules/hopse-frosch/) | 2-4 | 15 min | Uncredited | ⚠️ |
| [Hordes](rules/hordes/) | 2 | 60-120 min | Matt Wilson | ⚠️ |
| [Horizon Zero Dawn: The Board Game](rules/horizon-zero-dawn-the-board-game/) | 2-4 | 120-240 min | Sherwin Matthews | ❗ |
| [Hot Spot](rules/hot-spot/) | 2 | 45 min | Uncredited | ⚠️ |
| [Hotel](rules/hotel/) | 2-4 | 60 min | Denys Fisher | ⚠️ |
| [Hubba + Bubba](rules/hubba-bubba/) | 2-4 | 30 min | Uncredited | ⚠️ |
| [Hue](rules/hue/) | 2 | 60-120 min | John Hill | ❗ |
| [Hula Hippos](rules/hula-hippos/) | 2-4 | 10 min | Heinz Meister | ⚠️ |
| [Hungry Hungry Hippos](rules/hungry-hungry-hippos/) | 2-4 | 5 min | Fred Kroll | ⚠️ |
| [Husch Husch kleine Hexe](rules/husch-husch-kleine-hexe/) | 2-6 | 15 min | Heinz Meister | ✅ |
| [Husker Du?](rules/h-sker-d/) | 2+ | 15 min | Uncredited | ✅ |
| [Hydro Battle!](rules/hydro-battle/) | 2 | 30 min | Uncredited | ⚠️ |
| [Hyena chase](rules/hyena-chase/) | 2-4 | 20 min | Traditional | ⚠️ |
| [Hype](rules/hype/) | 2-6 | 60 min | Steve Fairnie, Willie Williams | ⚠️ |
| [Hyper Battle](rules/hyper-battle/) | 2 | 60 min | Uncredited | ❗ |
| [HysteriCoach](rules/hystericoach/) | 4-14 | 45 min | Andrea Chiarvesio, Luca Iennaco | ⚠️ |

### I

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [I Am, I Do](rules/i-am-i-do/) | 3-8 | 30 min | Uncredited | ⚠️ |
| [I Vant to Bite Your Finger](rules/i-vant-to-bite-your-finger/) | 2-4 | 15 min | Uncredited | ⚠️ |
| [I'm the Boss!](rules/i-m-the-boss/) | 3-6 | 60 min | Sid Sackson | ✅ |
| [Ice Cream](rules/ice-cream/) | 2-4 | 20 min | Uncredited | ⚠️ |
| [Ice War](rules/ice-war/) | 2 | 60 min | Keith Gross | ⚠️ |
| [IceTowers](rules/icetowers/) | 2-5 | 15 min | Andrew Looney | ✅ |
| [Ido](rules/ido/) | 2 | 20 min | Peter Pallat | ⚠️ |
| [Ierusalem: Anno Domini](rules/ierusalem-anno-domini/) | 1-4 | 60-90 min | Martino Chiacchiera, Silvano Sorrentino | ⚠️ |
| [If Wishes Were Fishes!](rules/if-wishes-were-fishes/) | 2-5 | 30 min | Peter Sarrett, Michael Adams | ✅ |
| [Igel Ärgern](rules/igel-rgern/) | 2-6 | 30 min | Doris Matthäus, Frank Nestel | ⚠️ |
| [Iki](rules/iki/) | 2-4 | 60-90 min | Koota Yamada | ❗ |
| [Iliad](rules/iliad/) | 2 | 30 min | Reiner Knizia | ⚠️ |
| [Illuminati](rules/illuminati/) | 2-8 | 60-180 min | Steve Jackson | ✅ |
| [Im Fadenkreuz: Europa](rules/im-fadenkreuz-europa/) | 2-6 | 45 min | Uncredited | ❗ |
| [Im Märchenwald](rules/im-m-rchenwald/) | 1-4 | 30 min | Uncredited | ⚠️ |
| [Image](rules/image/) | 3-6 | 45 min | Uncredited | ❗ |
| [Imagine](rules/imagine/) | 3-8 | 30 min | Shotaro Nakashima | ✅ |
| [Imaginiff](rules/imaginiff/) | 3-8 | 30-60 min | N/A | ✅ |
| [Imhotep: Builder of Egypt](rules/imhotep-builder-of-egypt/) | 2-4 | 40 min | Phil Walker-Harding | ✅ |
| [Imhotep: The Duel](rules/imhotep-the-duel/) | 2 | 30 min | Phil Walker-Harding | ✅ |
| [Imperial](rules/imperial/) | 2-6 | 120-180 min | Mac Gerdts | ❗ |
| [Imperial 2030](rules/imperial-2030/) | 2-6 | 120-180 min | Mac Gerdts | ❗ |
| [Imperium: Horizons](rules/imperium-horizons/) | 1-4 | 60-150 min | Nigel Buckle, Dávid Turczi | ❗ |
| [In the Footsteps of Darwin](rules/in-the-footsteps-of-darwin/) | 2-5 | 30 min | Grégory Grard, Matthieu Verdier | ✅ |
| [In the Year of the Dragon](rules/in-the-year-of-the-dragon/) | 2-5 | 75-100 min | Stefan Feld | ❗ |
| [Indigo](rules/indigo/) | 2-4 | 30 min | Reiner Knizia | ⚠️ |
| [Indonesia](rules/indonesia/) | 2-5 | 180-240 min | Jeroen Doumen, Joris Wiersinga | ✅ |
| [Ingenious](rules/ingenious/) | 1-4 | 45 min | Reiner Knizia | ✅ |
| [Inis](rules/inis/) | 2-4 | 60 min | Christian Martinez | ✅ |
| [Inkognito](rules/inkognito/) | 3-5 | 45-90 min | Leo Colovini, Alex Randolph | ✅ |
| [Inner Circle](rules/inner-circle/) | 2-4 | 30 min | Virginia Charves, Wayne J. Yee | ⚠️ |
| [Innovation](rules/innovation/) | 2-4 | 30-60 min | Carl Chudyk | ❗ |
| [International draughts](rules/international-draughts/) | 2 | 30-60 min |  | ✅ |
| [Isis & Osiris](rules/isis-osiris/) | 2-4 | 30 min | Michael Schacht | ✅ |
| [Isla Dorada](rules/isla-dorada/) | 3-6 | 60-90 min | Bruno Faidutti, Alan R. Moon, Andrea Angiolino, Piergiorgio Paglia | ✅ |
| [Isle of Skye: From Chieftain to King](rules/isle-of-skye-from-chieftain-to-king/) | 2-5 | 30-50 min | Andreas Pelikan, Alexander Pfister | ✅ |
| [Istanbul](rules/istanbul/) | 2-5 | 40-60 min | Rudiger Dorn | ✅ |

### J

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Jamaica](rules/jamaica/) | 2-6 | 30-60 min | Malcolm Braff, Bruno Cathala, Sébastien Pauchon | ⚠️ |
| [Jambo](rules/jambo/) | 2 | 45 min | Rüdiger Dorn | ✅ |
| [James Clavell's Tai-Pan](rules/james-clavell-s-tai-pan/) | 2-4 | 90 min | Ian Bailey, Albie Fiore | ⚠️ |
| [Jantaris](rules/jantaris/) | 2-5 | 60 min | Czech Board Games | ⚠️ |
| [Jarnac](rules/jarnac/) | 2 | 45 min | Emile Lombard | ⚠️ |
| [Java](rules/java/) | 2-4 | 90-120 min | Wolfgang Kramer, Michael Kiesling | ⚠️ |
| [Jedi Knights Trading Card Game](rules/jedi-knights-trading-card-game/) | 2 or 4 | 45-90 min | Tom Lischke | ✅ |
| [Jena-Auerstadt](rules/jena-auerstadt-the-battle-for-prussia-14-october-1806/) | 2 | 60-120 min | SPI Design Staff | ⚠️ |
| [Jerusalem](rules/jerusalem/) | 2-4 | 90 min | Michele Mura | ⚠️ |
| [Jeson Mor](rules/jeson-mor/) | 2 | 20 min | Traditional (Mongolian) | ⚠️ |
| [Jinsei Game](rules/jinsei-game/) | 2-6 | 60 min | Takara (based on The Game of Life by Reuben Klamer) | ❗ |
| [Johari](rules/johari/) | 2-4 | 60 min | Carlo Lavezzi | ✅ |
| [John Carter: Warlord of Mars](rules/john-carter-warlord-of-mars/) | 2-4 | 120-180 min | John & Deirdre Evans | ⚠️ |
| [John Company: Second Edition](rules/john-company-second-edition/) | 1–6 (this summary: 3–6 multiplayer) | Scenario dependent; Long 1710 can take twice as long | Cole Wehrle | ✅ |
| [Johnny Reb](rules/johnny-reb/) | 2+ | 120-240 min | John Hill | ⚠️ |
| [Journey Through Europe](rules/journey-through-europe/) | 2-6 | 60 min | Ravensburger | ⚠️ |
| [Judge Dredd](rules/judge-dredd/) | 2-6 | 90 min | Ian Livingstone | ✅ |
| [Jumbulaya](rules/jumbulaya/) | 2-4 | 45 min | Richard Darst | ❗ |
| [Jungle](rules/jungle/) | 2 | 30 min | Traditional | ⚠️ |
| [Jungle Party](rules/jungle-party/) | 2-4 | 15 min | Marco Teubner | ⚠️ |
| [Junta](rules/junta/) | 2-7 | 180 min | Vincent Tsao | ❗ |
| [Junta: Viva el Presidente!](rules/junta-viva-el-presidente/) | 3-5 | 45 min | Sebastian Resl, Christoph Reiser | ❗ |
| [Jurassic Parts](rules/jurassic-parts/) | 2-5 | 30-45 min | Kevin Lanzing | ✅ |
| [Jurassic Snack](rules/jurassic-snack/) | 2 | 15 min | Bruno Cathala | ✅ |
| [Jurassic World: The Legacy of Isla Nublar](rules/jurassic-world-the-legacy-of-isla-nublar/) | 2-4 | 90 min per session | Prospero Hall | ⚠️ |
| [Just4Fun](rules/just-4-fun/) | 2-4 | 30 min | Jürgen P. K. Grunau | ⚠️ |
| [Just4Fun Colours](rules/just4fun-colours/) | 2-4 | 30 min | Jürgen P. K. Grunau | ⚠️ |

### K

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [K2](rules/k2/) | 1-5 | 60 min | Adam Kaluza | ⚠️ |
| [Kahuna](rules/kahuna/) | 2 | 30 min | Günter Cornett | ⚠️ |
| [Kalah](rules/kalah/) | 2 | 15 min | William Julius Champion Jr. | ❗ |
| [Kaleidos](rules/kaleidos/) | 2-12 | 30-45 min | Spartaco Albertarelli | ✅ |
| [Kamakura](rules/kamakura/) | 2-6 | 180 min | West End Games | ⚠️ |
| [Kamisado](rules/kamisado/) | 2 | 20 min | Peter Burley | ✅ |
| [Kamon](rules/kamon/) | 2 | 15 min | Bruno Cathala | ⚠️ |
| [Kampen om Rai](rules/kampen-om-rai/) | 2-4 | 120 min | Unknown | ⚠️ |
| [Kanagawa](rules/kanagawa/) | 2-4 | 45 min | Bruno Cathala, Charles Chevallier | ❗ |
| [Kaooa](rules/kaooa/) | 2 | 15 min | Traditional (Indian) | ⚠️ |
| [Karawane](rules/karawane/) | 2-5 | 45 min | Rüdiger Dorn | ⚠️ |
| [Karuba](rules/karuba/) | 2-4 | 40 min | Rüdiger Dorn | ✅ |
| [Kasserine Pass](rules/kasserine-pass/) | 2 | 120 min | John Hill | ⚠️ |
| [Katarenga](rules/katarenga/) | 2 | 20 min | David Parlett | ⚠️ |
| [Katro](rules/katro/) | 2 | 30 min | Traditional (Malagasy) | ⚠️ |
| [Keltis](rules/keltis/) | 2-4 | 30 min | Reiner Knizia | ⚠️ |
| [Kemet: Blood and Sand](rules/kemet-blood-and-sand/) | 2-5 | 90 min | Jacques Bariot, Guillaume Montiage | ❗ |
| [Kensington](rules/kensington/) | 2 | 30 min | Brian Taylor, Peter Forbes | ⚠️ |
| [Kerala: The Way of the Elephant](rules/kerala-the-way-of-the-elephant/) | 2-5 | 30 min | Kirsten Hiese | ❗ |
| [Kerrunch](rules/kerrunch/) | 2 | 30 min | Andy Jones | ❗ |
| [Key Largo](rules/key-largo/) | 3-5 | 45 min | Paul Randles, Mike Selinker, Bruno Faidutti | ⚠️ |
| [Key to the Kingdom](rules/key-to-the-kingdom/) | 2-6 | 60 min | The Restoration Team | ✅ |
| [Keyflower](rules/keyflower/) | 2-6 | 90-120 min | Sebastian Bleasdale, Richard Breese | ⚠️ |
| [Khôra: Rise of an Empire](rules/kh-ra-rise-of-an-empire/) | 2-4 | 75 min | Head Quarter Simulation Game Club | ✅ |
| [Kill Doctor Lucky](rules/kill-doctor-lucky/) | 2-7 | 45 min | James Ernest | ✅ |
| [Killer Bunnies and the Quest for the Magic Carrot](rules/killer-bunnies-and-the-quest-for-the-magic-carrot/) | 2-8 | 90 min | Jeffrey Neil Bellinger | ✅ |
| [King of New York](rules/king-of-new-york/) | 2-6 | 40 min | Richard Garfield | ✅ |
| [King of Tokyo](rules/king-of-tokyo/) | 2-6 | 30 min | Richard Garfield | ✅ |
| [King Oil](rules/king-oil/) | 2-4 | 60 min | Thomas A. Dunn | ⚠️ |
| [Kingdom Builder](rules/kingdom-builder/) | 2-4 | 45 min | Donald X. Vaccarino | ✅ |
| [Kingdoms](rules/kingdoms/) | 2-4 | 45 min | Reiner Knizia | ✅ |
| [Kingmaker](rules/kingmaker/) | 2-6 | 240 min | Andrew McNeil | ✅ |
| [Kings & Things](rules/kings-and-things/) | 2-4 | 180 min | Tom Wham | ⚠️ |
| [Kingsburg](rules/kingsburg/) | 2-5 | 90 min | Andrea Chiarvesio, Luca Iennaco | ❗ |
| [Kitty Bitty](rules/kitty-bitty/) | 2-4 | 10 min | Florian Fay | ❗ |
| [Klondike](rules/klondike/) | 2-6 | 60 min | Stephen B. Ramp | ⚠️ |
| [Knights of Camelot](rules/knights-of-camelot/) | 2-6 | 180 min | Tom Dalgliesh, Ron Gibson | ❗ |
| [Konane](rules/konane/) | 2 | 20 min |  | ✅ |
| [Koryŏ](rules/kory/) | 2-4 | 20 min | Gary Kim | ⚠️ |
| [Kraken Attack!](rules/kraken-attack/) | 1-4 | 25 min | Esteban Bauza, Antoine Bauza | ✅ |
| [Kremlin](rules/kremlin/) | 3-6 | 120 min | Urs Hostettler | ✅ |
| [Krosmaster Arena](rules/krosmaster-arena/) | 2-4 | 45 min | Nicolas Degouy, Édouard Guiton | ❗ |
| [Krypto](rules/krypto/) | 1-10 | 15 min | Daniel Yovich | ⚠️ |
| [Kulami](rules/kulami/) | 2 | 30 min | Andreas Kuhnekath | ⚠️ |
| [Kutná Hora: The City of Silver](rules/kutn-hora-the-city-of-silver/) | 2-4 | 120 min | Ondřej Bystroň, Petr Čáslava, Pavel Jarosch | ❗ |
| [KuZOOkA](rules/kuzooka/) | 2-6 | 30-45 min | Leo Colovini | ⚠️ |

### L

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [L'Attaque](rules/lattaque/) | 2 | 45 min | Hermance Edan | ⚠️ |
| [La Boca](rules/la-boca/) | 3-6 | 40 min | Inka Brand, Markus Brand | ⚠️ |
| [La Citta](rules/la-citt/) | 2-5 | 90-120 min | Gerd Fenchel | ❗ |
| [La Grande Armee](rules/la-grande-arm-e/) | 2 | 180-360 min | Richard Berg | ⚠️ |
| [La Granja](rules/la-granja/) | 1-4 | 90-120 min | Andreas Odendahl, Michael Keller | ❗ |
| [La-Trel](rules/la-trel/) | 2 | 30-45 min | Richard Morgan | ⚠️ |
| [Laborigines](rules/laborigines/) | 2-6 | 45-90 min | Tomas Uhlir, Jakub Uhlir | ✅ |
| [Labyrinth](rules/labyrinth/) | 1-2 | 120-180 min | Volko Ruhnke | ❗ |
| [Lamlameta](rules/lamlameta/) | 2 | 15-30 min |  | ⚠️ |
| [Lancaster](rules/lancaster/) | 2-5 | 60 min | Matthias Cramer | ✅ |
| [Landslide](rules/landslide/) | 2-4 | 60 min | Uncredited | ⚠️ |
| [Las Vegas](rules/las-vegas/) | 2-5 | 30 min | Rudiger Dorn | ✅ |
| [Lasca](rules/lasca/) | 2 | 20 min | Emanuel Lasker | ✅ |
| [Last Message](rules/last-message/) | 3-8 | 15 min | Juhwa Lee, Giung Kim | ✅ |
| [Last Night on Earth: The Zombie Game](rules/last-night-on-earth-the-zombie-game/) | 2-6 | 60-90 min | Jason C. Hill | ❗ |
| [Last Will](rules/last-will/) | 2-5 | 45-75 min | Vladimir Suchy | ❗ |
| [Layli Goobalay](rules/layli-goobalay/) | 2 | 15-30 min |  | ⚠️ |
| [Le Cochon qui rit](rules/le-cochon-qui-rit/) | 2-4 | 15 min | Uncredited | ⚠️ |
| [Le Havre](rules/le-havre/) | 1-5 | 100-200 min | Uwe Rosenberg | ❗ |
| [LEADERS: The Combined Strategy Game](rules/leaders-the-combined-strategy-game/) | 2-6 | 60-90 min | Manfred Lamplmair, Reinhard Kern | ❗ |
| [League of Six](rules/league-of-six/) | 3-5 | 60 min | Vladimir Suchy | ❗ |
| [Leap Frog](rules/leap-frog/) | 2-4 | 20 min | Uncredited | ❗ |
| [Legend of the Burning Sands](rules/legend-of-the-burning-sands/) | 2 | 60-90 min | Dave Williams, John Zinser | ❗ |
| [Legend of the Five Rings: The Card Game](rules/legend-of-the-five-rings-the-card-game/) | 2 | 45-90 min | Brad Andres, Erik Dahlman, Nate French | ❗ |
| [Legendary: A Marvel Deck Building Game](rules/legendary-a-marvel-deck-building-game/) | 1-5 | 30-60 min | Devin Low | ❗ |
| [Lego Heroica](rules/lego-heroica/) | 2-4 | 10-20 min | Cephas Howard | ❗ |
| [Leonardo da Vinci](rules/leonardo-da-vinci/) | 2-5 | 60-90 min | Flaminia Brasini, Virginio Gigli, Stefano Luperto, Antonio Tinto | ❗ |
| [Letters from Whitechapel](rules/letters-from-whitechapel/) | 2-6 | 120 min | Gabriele Mari, Gianluca Santopietro | ❗ |
| [Lewis & Clark: The Expedition](rules/lewis-clark-the-expedition/) | 1-5 | 120 min | Cédrick Chaboussit | ❗ |
| [Liar's Dice](rules/liar-s-dice/) | 2+ | 15-30 min |  | ⚠️ |
| [Libertalia: Winds of Galecrest](rules/libertalia-winds-of-galecrest/) | 1-6 | 45-60 min | Paolo Mori | ✅ |
| [Life as a BlackMan](rules/life-as-a-blackman/) | 2-6 | 15-45 min |  | ⚠️ |
| [Lifeboats](rules/lifeboats/) | 3-6 | 60 min |  | ❗ |
| [Linq](rules/linq/) | 4-8 | 30-45 min | Erik Nielsen | ✅ |
| [Little Town](rules/little-town/) | 2-4 | 45 min | Shun Taguchi, Aya Taguchi | ✅ |
| [Living Forest](rules/living-forest/) | 2-4 | 40 min | Aske Christiansen | ✅ |
| [London](rules/london/) | 2-4 | 60-90 min | Martin Wallace | ❗ |
| [Long Shot](rules/long-shot/) | 2-6 | 30-45 min |  | ⚠️ |
| [Loony Quest](rules/loony-quest/) | 2-5 | 20 min | Laurent Escoffier, David Franck | ❗ |
| [Looot](rules/looot/) | 2-4 | 30-45 min | Charles Chevallier, Laurent Escoffier | ❗ |
| [Loopin' Louie](rules/loopin-louie/) | 2-4 | 10 min |  | ⚠️ |
| [Lord of the Fries](rules/lord-of-the-fries/) | 3-8 | 30 min | James Ernest | ✅ |
| [Lord of the Rings: The Confrontation](rules/lord-of-the-rings-the-confrontation/) | 2 | 30 min | Reiner Knizia | ❗ |
| [Lords of Vegas](rules/lords-of-vegas/) | 2-4 | Not stated in the source rulebook | James Ernest & Mike Selinker | ✅ |
| [Lords of Waterdeep](rules/lords-of-waterdeep/) | 2-5 | 60-120 min | Peter Lee, Rodney Thompson | ✅ |
| [Lost Ruins of Arnak](rules/lost-ruins-of-arnak/) | 1-4 | 30-120 min | Min, Elwen | ❗ |
| [Lost Treasure](rules/lost-treasure/) | 2-4 | 30-60 min |  | ⚠️ |
| [Lost Worlds](rules/lost-worlds/) | 2 | 15-30 min | Alfred Leonardi | ✅ |
| [Lotus](rules/lotus/) | 2-4 | 20-30 min | Jordan Goddard, Mandy Goddard | ❗ |
| [Louis XIV](rules/louis-xiv/) | 2-4 | 75-100 min | Rudiger Dorn | ⚠️ |
| [Lowenherz](rules/l-wenherz/) | 3-4 | 60-80 min | Klaus Teuber | ❗ |
| [Lowlands](rules/lowlands/) | 2-4 | 50-100 min | Claudia Partenheimer, Ralf Partenheimer | ❗ |
| [Luck of the Draw](rules/luck-of-the-draw/) | 4-8 | 30 min | Garrett J. Donner, Michael S. Steer | ⚠️ |
| [Lucky Numbers](rules/lucky-numbers/) | 2-4 | 20 min | Michael Schacht | ✅ |
| [ludus duodecim scriptorum](rules/ludus-duodecim-scriptorum/) | 2 | 30-60 min |  | ⚠️ |
| [Ludus latrunculorum](rules/ludus-latrunculorum/) | 2 | 30-60 min |  | ⚠️ |
| [Luftwaffe](rules/luftwaffe/) | 2 | 120-240 min |  | ❗ |
| [Lunch Money](rules/lunch-money/) | 2+ | 30 min | John Yates | ⚠️ |
| [Luxor](rules/luxor/) | 2-4 | 45 min | Rüdiger Dorn | ❗ |
| [Luzhanqi](rules/luzhanqi/) | 2-4 | 30-60 min | Traditional | ⚠️ |
| [LYNGK](rules/lyngk/) | 2 | 30-60 min | Kris Burm | ✅ |

### M

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Macao](rules/macao/) | 2-4 | 90-120 min | Stefan Feld | ❗ |
| [Machi Koro](rules/machi-koro/) | 2-4 | Under 30 min | Masao Suganuma | ✅ |
| [Macroscope](rules/macroscope/) | 2-6 | 20-30 min | Seth Hiatt | ⚠️ |
| [Mad Gab](rules/mad-gab/) | 2-12 | 30 min | Uncredited | ⚠️ |
| [Maestro](rules/maestro/) | 2-4 | 45 min | Reiner Knizia | ⚠️ |
| [Mafia de Cuba](rules/mafia-de-cuba/) | 6-12 | 15-30 min | Loic Lamy, Philippe des Pallieres | ⚠️ |
| [Mag Blast: Third Edition](rules/mag-blast-third-edition/) | 2-8 | 60 min | Anders M. Petersen, Christian T. Petersen | ❗ |
| [Mage Knight](rules/mage-knight/) | 2-8 | 60-120 min | Jordan Weisman, Kevin Barrett | ❗ |
| [Mage Knight Board Game](rules/mage-knight-board-game/) | 1-4 | 120-240 min | Vlaada Chvatil | ⚠️ |
| [Mage Knight Dungeons](rules/mage-knight-dungeons/) | 2-5 | 60-120 min | Jordan Weisman, Kevin Barrett | ❗ |
| [Mage Wars Arena](rules/mage-wars-arena/) | 2 | 90 min | Bryan Pope | ❗ |
| [Magic Labyrinth: Card Game](rules/magic-labyrinth-card-game/) | 2-6 | 10-20 min | Dirk Baumann | ⚠️ |
| [Magic Maze](rules/magic-maze/) | 1-8 | 15 min | Kasper Lapp | ❗ |
| [Magic Realm](rules/magic-realm/) | 1-16 | 240+ min | Richard Hamblen | ❗ |
| [Maharaja: The Game of Palace Building in India](rules/maharaja-the-game-of-palace-building-in-india/) | 2-5 | 90 min | Wolfgang Kramer, Michael Kiesling | ⚠️ |
| [Mahjong](rules/mahjong/) | 4 | 120 min | Traditional | ❗ |
| [Malefiz](rules/malefiz/) | 2-4 | 30-45 min | Werner Schoppner | ⚠️ |
| [Mall Madness](rules/mall-madness/) | 2-4 | 30 min | Jim Wickstead | ⚠️ |
| [Mall of Horror](rules/mall-of-horror/) | 3-6 | 60 min | Nicolas Normandon | ❗ |
| [Mamma Mia!](rules/mamma-mia/) | 2-5 | 30 min | Uwe Rosenberg | ❗ |
| [Man O' War](rules/man-o-war/) | 2 | 120-180 min | Uncredited (Games Workshop) | ✅ |
| [Mangala](rules/mangala/) | 2 | 15-30 min | Traditional | ⚠️ |
| [Manhattan](rules/manhattan/) | 2-4 | 45 min | Andreas Seyfarth | ❗ |
| [Manila](rules/manila/) | 3-5 | 60 min | Franz-Benno Delonge | ❗ |
| [Manoeuvre](rules/manoeuvre/) | 2 | 60 min | Jeff Horger | ❗ |
| [Mansions of Madness: First Edition](rules/mansions-of-madness-first-edition/) | 2-5 | 120-180 min | Corey Konieczka | ❗ |
| [Mansions of Madness: Second Edition](rules/mansions-of-madness-second-edition/) | 1-5 | 120-180 min | Nikki Valens | ❗ |
| [Maple Valley](rules/maple-valley/) | 1-5 | 60-90 min | Roberta Taylor | ⚠️ |
| [March Madness](rules/march-madness/) | 2+ | 90-120 min | Ted Hoff | ⚠️ |
| [Mare Balticum](rules/mare-balticum/) | 2-4 | 45-60 min | Ragnar Brothers | ⚠️ |
| [Mare Nostrum](rules/mare-nostrum/) | 3-5 | 90-120 min | Serge Laget | ❗ |
| [Marengo: Napoleon in Italy, 14 June 1800](rules/marengo-napoleon-in-italy-14-june-1800/) | 2 | 60-120 min | Uncredited (SPI) | ⚠️ |
| [Maria](rules/maria/) | 3 | 180-300 min | Richard Sivel | ❗ |
| [Marrakech](rules/marrakech/) | 2-4 | 20-30 min | Dominique Ehrhard | ❗ |
| [Marrakesh](rules/marrakesh/) | 2-4 | 90-120 min | Stefan Feld | ❗ |
| [Martian Dice](rules/martian-dice/) | 2+ | 10 min | Scott Almes | ⚠️ |
| [Marvel HeroClix: Infinity Challenge](rules/marvel-heroclix-infinity-challenge/) | 2+ | 30-60 min | Jordan Weisman | ❗ |
| [Marvel Heroes](rules/marvel-heroes/) | 2-4 | 120-180 min | Marco Maggi, Francesco Nepitello, Roberto Di Meglio | ❗ |
| [Mascarade](rules/mascarade/) | 2-13 | 30 min | Bruno Faidutti | ⚠️ |
| [Masons](rules/masons/) | 2-4 | 60 min | Leo Colovini | ❗ |
| [Master Fox](rules/master-fox/) | 2-4 | 20 min | Frederic Vuagnat | ⚠️ |
| [Master Labyrinth](rules/master-labyrinth/) | 2-4 | 45 min | Max J. Kobbert | ⚠️ |
| [Master of Orion: The Board Game](rules/master-of-orion-the-board-game/) | 2-4 | 30-60 min | Ekaterina Gorn, Igor Sklyuev | ⚠️ |
| [Mastermind](rules/mastermind/) | 2 | 20 min | Mordecai Meirowitz | ❗ |
| [Masterpiece](rules/masterpiece/) | 3-6 | 60 min | Uncredited (Parker Brothers) | ⚠️ |
| [Match of the Penguins](rules/match-of-the-penguins/) | 2-6 | 20 min | Bruno Faidutti, Spartaco Albertarelli | ⚠️ |
| [Mechs vs. Minions](rules/mechs-vs-minions/) | 2-4 | 60-90 min | Chris Cantrell, Rick Ernst, Stone Librande, Prashant Saraswat, Nathan Tiras | ❗ |
| [MechWar '77](rules/mechwar-77/) | 2 | 120 min | Jim Dunnigan | ⚠️ |
| [Medici](rules/medici/) | 2-6 | 60 min | Reiner Knizia | ⚠️ |
| [Medici vs Strozzi](rules/medici-vs-strozzi/) | 2 | 30 min | Reiner Knizia | ⚠️ |
| [Medina](rules/medina/) | 2-4 | 60 min | Stefan Dorra | ⚠️ |
| [Mega-Mania](rules/mega-mania/) | 2-4 | 120 min | Richard Halliwell | ❗ |
| [Mehen](rules/mehen/) | 2-6 | 30 min | Traditional (Ancient Egyptian) | ⚠️ |
| [Melee](rules/melee/) | 2+ | 30-60 min | Steve Jackson | ❗ |
| [Memoir '44](rules/memoir-44/) | 2 | 30-60 min | Richard Borg | ✅ |
| [Menara](rules/menara/) | 1-4 | 45 min | Oliver Richtberg | ✅ |
| [Merchant of Venus](rules/merchant-of-venus/) | 1-4 | 180 min | Richard Hamblen | ❗ |
| [Merchants & Marauders](rules/merchants-marauders/) | 2-4 | 180 min | Christian Marcussen, Kasper Aagaard | ❗ |
| [Merchants of Amsterdam](rules/merchants-of-amsterdam/) | 3-5 | 60 min | Reiner Knizia | ⚠️ |
| [Mertwig's Maze](rules/mertwig-s-maze/) | 2-9 | 60 min | Tom Wham | ⚠️ |
| [Merv: The Heart of the Silk Road](rules/merv-the-heart-of-the-silk-road/) | 1-4 | 75-120 min | Fabio Lopiano | ❗ |
| [Meschugge](rules/meschugge/) | 2-6 | 15 min | Bernhard Weber | ⚠️ |
| [Mesopotamia](rules/mesopotamia/) | 2-4 | 60-90 min | Klaus-Jurgen Wrede | ⚠️ |
| [Message in a Bottle](rules/message-in-a-bottle/) | 2-8 | 20 min | Alley Cat Games | ⚠️ |
| [Metro](rules/metro/) | 2-6 | 30-45 min | Dirk Henn | ✅ |
| [Metropolis](rules/metropolis/) | 2-6 | 45 min | Sid Sackson | ⚠️ |
| [Metropolys](rules/metropolys/) | 2-4 | 30 min | Sebastien Pauchon | ✅ |
| [Mexica](rules/mexica/) | 2-4 | 90 min | Wolfgang Kramer, Michael Kiesling | ⚠️ |
| [Mexican Train](rules/mexican-train/) | 2-8 | 20-30 min | Traditional | ⚠️ |
| [Mhing](rules/mhing/) | 2-6 | 45 min | Unknown | ⚠️ |
| [Mice and Mystics](rules/mice-and-mystics/) | 1-4 | 60-90 min | Jerry Hawthorne | ❗ |
| [Micro Armour: The Game - WWII](rules/micro-armour-the-game-wwii/) | 2+ | 120 min | GHQ | ⚠️ |
| [Micropul](rules/micropul/) | 1-2 | 15 min | Jean-Francois Lassonde | ✅ |
| [Microworld](rules/microworld/) | 2 | 15-30 min | Paolo Vallerga, Martino Chiacchiera | ⚠️ |
| [Middle Earth](rules/middle-earth/) | 2-4 | 60-120 min | Various | ⚠️ |
| [Middle-earth Collectible Card Game](rules/middle-earth-collectible-card-game/) | 2-5 | 120 min | Coleman Charlton | ⚠️ |
| [Middle-Earth Quest](rules/middle-earth-quest/) | 2-4 | 180 min | Corey Konieczka, Christian T. Petersen | ❗ |
| [Midway](rules/midway/) | 2 | 120-180 min | Larry Pinsky, Lindsley Schutz | ⚠️ |
| [Mighty Warriors](rules/mighty-warriors/) | 2 | 30 min | Games Workshop | ❗ |
| [Mijnlieff](rules/mijnlieff/) | 2 | 10-15 min | Andy Hopwood | ⚠️ |
| [MindTrap](rules/mindtrap/) | 2+ | 60 min | Richard Fast | ⚠️ |
| [Mine a Million](rules/mine-a-million/) | 2-6 | 120 min | Unknown (Waddingtons) | ❗ |
| [Minecraft: Builders & Biomes](rules/minecraft-builders-biomes/) | 2-4 | 30-60 min | Ulrich Blum | ❗ |
| [Minion Hunter](rules/minion-hunter/) | 2-6 | 60 min | Lester W. Smith | ❗ |
| [Mission: Red Planet](rules/mission-red-planet/) | 2-6 | 45-90 min | Bruno Faidutti, Bruno Cathala | ❗ |
| [Mississippi](rules/mississippi/) | 3-5 | 45 min | Eugen Oker | ⚠️ |
| [Mississippi Queen](rules/mississippi-queen/) | 3-5 | 30-45 min | Werner Hodel | ❗ |
| [Mister X](rules/mister-x/) | 2-5 | 45 min | Gunter Baars | ⚠️ |
| [Mister Zero](rules/mister-zero/) | 2-6 | 30 min | Alex Randolph | ⚠️ |
| [Mixmo](rules/mixmo/) | 2-6 | 15 min | Unknown | ⚠️ |
| [Mixtour](rules/mixtour/) | 2 | 20 min | Dieter Stein | ⚠️ |
| [MLB Showdown](rules/mlb-showdown/) | 2 | 30 min | Mike Elliott | ⚠️ |
| [Mmm!](rules/mmm/) | 1-4 | 20 min | Reiner Knizia | ⚠️ |
| [Modern Art](rules/modern-art/) | 3-5 | 45 min | Reiner Knizia | ✅ |
| [Modern Naval Battles](rules/modern-naval-battles/) | 2-6 | 45 min | Dan Verssen | ⚠️ |
| [Moeraki: Kemu](rules/moeraki-kemu/) | 2 | 3-25 min | Stefan Kiehl | ✅ |
| [Mole Rats in Space](rules/mole-rats-in-space/) | 2-4 | 20 min | Matt Leacock | ❗ |
| [Mombasa](rules/mombasa/) | 2-4 | 75-150 min | Alexander Pfister | ❗ |
| [Momentum](rules/momentum/) | 2 | 15 min | Jared Scarborough | ⚠️ |
| [Mondo](rules/mondo/) | 1-4 | 20-30 min | Michael Schacht | ⚠️ |
| [Monopoly](rules/monopoly/) | 2-8 | 60-180 min | Charles Darrow, Elizabeth Magie | ❗ |
| [Monopoly Gamer](rules/monopoly-gamer/) | 2-4 | 30 min | Uncredited (Hasbro) | ❗ |
| [Monopoly Junior](rules/monopoly-junior/) | 2-4 | 30 min | Uncredited (Hasbro) | ✅ |
| [Monopoly: Here and Now](rules/monopoly-here-and-now/) | 2-8 | 60-180 min | Uncredited (Hasbro) | ⚠️ |
| [Monopoly: The Simpsons](rules/monopoly-the-simpsons/) | 2-6 | 60-180 min | Uncredited (Hasbro) | ⚠️ |
| [Monster My Neighbor](rules/monster-my-neighbor/) | 3-8 | 20 min | Pesu Nabeno | ❗ |
| [Monster Trap](rules/monster-trap/) | 2-4 | 15 min | Inka Brand, Markus Brand | ✅ |
| [Monsterpocalypse](rules/monsterpocalypse/) | 2 | 60 min | Matt Wilson | ❗ |
| [Monty Python Fluxx](rules/monty-python-fluxx/) | 2-6 | 10-40 min | Andrew Looney | ⚠️ |
| [Mord im Arosa](rules/mord-im-arosa/) | 2-6 | 30 min | Alessandro Zucchini | ✅ |
| [Mordheim](rules/mordheim/) | 2+ | 60-180 min | Tuomas Pirinen, Alessio Cavatore | ✅ |
| [Morris the Dodo](rules/morris-the-dodo/) | 2-4 | 10 min | Gyom, Emilie Soleil, Jerome Soleil | ✅ |
| [Mosaic: A Story of Civilization](rules/mosaic-a-story-of-civilization/) | 1-6 | 90-120 min | Glenn Drover | ❗ |
| [Mountain Goats](rules/mountain-goats/) | 2-4 | 20 min | Stefan Risthaus | ✅ |
| [Mountains of Madness](rules/mountains-of-madness/) | 3-5 | 60-90 min | Rob Daviau | ❗ |
| [Mouse Trap](rules/mouse-trap/) | 2-4 | 30 min | Uncredited (Hasbro) | ⚠️ |
| [Mow](rules/mow/) | 2-10 | 15 min | Bruno Cathala | ✅ |
| [Mr. Jack](rules/mr-jack/) | 2 | 30 min | Bruno Cathala, Ludovic Maublanc | ❗ |
| [Mr. Jack in New York](rules/mr-jack-in-new-york/) | 2 | 30 min | Bruno Cathala, Ludovic Maublanc | ❗ |
| [Mr. Jack Pocket](rules/mr-jack-pocket/) | 2 | 15 min | Bruno Cathala, Ludovic Maublanc | ✅ |
| [Mr. President](rules/mr-president/) | 2-4 | 90 min | Jack Carmichael | ❗ |
| [Ms. Monopoly](rules/ms-monopoly/) | 2-6 | 60-120 min | Uncredited (Hasbro) | ❗ |
| [Mu and Lots More](rules/mu-and-lots-more/) | 2-6 | 30-60 min | Doris Matthaus, Frank Nestel | ⚠️ |
| [My City](rules/my-city/) | 2-4 | 30 min | Reiner Knizia | ❗ |
| [My First Castle Panic](rules/my-first-castle-panic/) | 1-4 | 20 min | Justin De Witt | ❗ |
| [My First Stone Age](rules/my-first-stone-age/) | 2-4 | 15 min | Marco Teubner | ⚠️ |
| [Mycelia](rules/mycelia/) | 1-4 | 45 min | Dan Halstad | ✅ |
| [Mykerinos](rules/mykerinos/) | 2-4 | 45-60 min | Nicolas Oury | ❗ |
| [Myrmes](rules/myrmes/) | 2-4 | 60-120 min | Yoann Levet | ❗ |
| [Mysterium](rules/mysterium/) | 2-7 | 42 min | Oleksandr Nevskiy, Oleg Sidorenko | ❗ |
| [Mysterium Kids: Captain Echo's Treasure](rules/mysterium-kids-captain-echo-s-treasure/) | 2-6 | 21 min | Antonin Boccara, Yves Hirschfeld | ❗ |
| [Mystery Date](rules/mystery-date/) | 2-4 | 30 min | Uncredited (Milton Bradley) | ⚠️ |
| [Mystery of the Abbey](rules/mystery-of-the-abbey/) | 3-6 | 60-90 min | Bruno Faidutti, Serge Laget | ❗ |
| [Mythos Tales](rules/mythos-tales/) | 1-8 | 60-120 min | Hal Eccles | ✅ |

### N

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Nanuk](rules/nanuk/) | 5-8 | 45 min | Mark Goadrich, Brett Myers | ✅ |
| [Navegador](rules/navegador/) | 2-5 | 60-90 min | Mac Gerdts | ✅ |
| [Nemesis](rules/nemesis/) | 1-5 | 90-180 min | Adam Kwapiński | ✅ |
| [Nemesis: Lockdown](rules/nemesis-lockdown/) | 1-5 | 90-180 min | Adam Kwapiński | ✅ |
| [Neuroshima Hex!](rules/neuroshima-hex/) | 2-4 | 30 min | Michal Oracz | ✅ |
| [New Angeles](rules/new-angeles/) | 4–6 | Not specified in the supplied rulebooks | James Kniffen | ⚠️ |
| [Newton](rules/newton/) | 1-4 | 90 min | Simone Luciani, Nestore Mangone | ✅ |
| [Next Station: London](rules/next-station-london/) | 1-4 | 25 min | Matthew Dunstan | ✅ |
| [Nexus Ops](rules/nexus-ops/) | 2-4 | 90 min | Charlie Catino, Steven Kimball | ❗ |
| [Njet!](rules/njet/) | 2-5 | 30 min | Stefan Dorra | ✅ |
| [No Thanks!](rules/no-thanks/) | 3-7 | 20 min | Thorsten Gimmler | ✅ |
| [Notre Dame](rules/notre-dame/) | 2-5 | 45-75 min | Stefan Feld | ❗ |
| [Nova Luna](rules/nova-luna/) | 1-4 | 30 min | Uwe Rosenberg | ✅ |
| [Nuclear War](rules/nuclear-war/) | 2-6 | 60 min | Douglas Malewicki | ✅ |
| [Nuns on the Run](rules/nuns-on-the-run/) | 2-8 | 45 min | Frederic Moyersoen | ❗ |
| [Nyctophobia](rules/nyctophobia/) | 3-5 | 30-45 min | Catherine Stippell | ❗ |

### O

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Oath: Chronicles of Empire and Exile](rules/oath-chronicles-of-empire-and-exile/) | 2–6 (multiplayer rules; no automated opponent) | 45–150 minutes | Cole Wehrle | ✅ |
| [Obsession](rules/obsession/) | 2-4 | 60-90 min | Dan Hallagan | ✅ |
| [Oceans](rules/oceans/) | 2-4 | 60-90 min | Nick Bentley, Dominic Crapuchettes, Ben Goldman, Brian O'Neill | ❗ |
| [Octi](rules/octi/) | 2 | 30 min | Donald Green | ✅ |
| [Odin's Ravens](rules/odin-s-ravens/) | 2 | 30 min | Thorsten Gimmler | ✅ |
| [Odysseus](rules/odysseus/) | 3-6 | 30 min | Dominique Erhard | ❗ |
| [Ogre](rules/ogre/) | 2 | 60 min | Steve Jackson | ❗ |
| [Okiya](rules/okiya/) | 2 | 10-20 minutes | Bruno Cathala | ✅ |
| [Oltre Mare](rules/oltre-mare/) | 2-5 | 60 minutes | Emanuele Ornella | ⚠️ |
| [Olympos](rules/olympos/) | 2-5 | 60-90 minutes | Philippe Keyaerts | ❗ |
| [Omen: A Reign of War](rules/omen-a-reign-of-war/) | 2 | 30 minutes | John Clowdus | ✅ |
| [On Mars](rules/on-mars/) | 1-4 | 90-150 minutes | Vital Lacerda | ✅ |
| [On the Dot](rules/on-the-dot/) | 1-4 | 15 minutes | Dominique Bodin | ✅ |
| [Onitama](rules/onitama/) | 2 | 15 minutes | Shimpei Sato | ✅ |
| [Onward](rules/onward/) | 2-4 | 45-90 minutes | Skytear Games | ❗ |
| [Operation](rules/operation/) | 1+ | 10 minutes | John Spinello | ⚠️ |
| [Ora et Labora](rules/ora-et-labora/) | 1-4 | 60-180 minutes | Uwe Rosenberg | ❗ |
| [Orchard](rules/orchard/) | 1-2+ | 10 minutes | Mark Tuck | ✅ |
| [Oregon](rules/oregon/) | 2-4 | 45 minutes | Henrik Berg, Ase Berg | ⚠️ |
| [Orient Express](rules/orient-express/) | 2-6 | 60-90 minutes | Jumbo | ✅ |
| [Oriflamme](rules/oriflamme/) | 3-5 | 15-30 minutes | Adrien Hesling, Axel Hesling | ✅ |
| [Oriflamme: Ablaze](rules/oriflamme-ablaze/) | 3-5 | 15-30 minutes | Adrien Hesling, Axel Hesling | ❗ |
| [Oriflamme: Alliance](rules/oriflamme-alliance/) | 3-5 | 15-30 minutes | Adrien Hesling, Axel Hesling | ⚠️ |
| [Origin](rules/origin/) | 2-4 | 45-60 minutes | Andrea Mainini | ❗ |
| [Orleans](rules/orl-ans/) | 2-4 | 90 minutes | Reiner Stockhausen | ✅ |
| [Ouk Chatrang](rules/ouk-chatrang/) | 2 | 30-60 minutes | Traditional | ⚠️ |
| [Oust](rules/oust/) | 2 | 30-60 minutes | Mark Steere | ⚠️ |
| [Outburst!](rules/outburst/) | 4+ | 30 minutes | Brian Hersch | ⚠️ |
| [Outdoor Survival](rules/outdoor-survival/) | 2-4 | 60-120 minutes | Jim Dunnigan | ✅ |
| [Outfoxed!](rules/outfoxed/) | 2-4 | 15 minutes | Marisa Pena, Colt Tipton-Johnson | ⚠️ |

### P

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Pacific Typhoon](rules/pacific-typhoon/) | 3-7 | 60 minutes | Ben Knight | ✅ |
| [Pacific Victory: War in the Pacific 1941-45](rules/pacific-victory-war-in-the-pacific-1941-45/) | 2 | 120-240 minutes | Tom Dalgliesh | ❗ |
| [Paco Sako](rules/paco-sako/) | 2 | 10-20 minutes | Felix Albers | ⚠️ |
| [Pah Tum](rules/pah-tum/) | 2 | 15-30 minutes | Traditional (Assyrian) | ⚠️ |
| [Pairs](rules/pairs/) | 2-8 | 15 minutes | James Ernest, Paul Peterson | ✅ |
| [Paladins of the West Kingdom](rules/paladins-of-the-west-kingdom/) | 1-4 | 90-120 minutes | Shem Phillips, S J Macdonald | ❗ |
| [Paleo](rules/paleo/) | 2-4 | 45-60 minutes | Peter Rustemeyer | ❗ |
| [Pandemic](rules/pandemic/) | 2-4 | 45 min | Matt Leacock | ✅ |
| [Pandemic Legacy: Season 0](rules/pandemic-legacy-season-0/) | 2-4 | 45-60 minutes per session | Matt Leacock, Rob Daviau | ❗ |
| [Pandemic Legacy: Season 1](rules/pandemic-legacy-season-1/) | 2-4 | 60 minutes per session | Matt Leacock, Rob Daviau | ✅ |
| [Pandemic Legacy: Season 2](rules/pandemic-legacy-season-2/) | 2-4 | 60 minutes per session | Matt Leacock, Rob Daviau | ❗ |
| [Panzer Leader](rules/panzer-leader/) | 2 | 60-180 minutes | James Dunnigan | ❗ |
| [PanzerBlitz](rules/panzerblitz/) | 2 | 60-180 minutes | James Dunnigan | ❗ |
| [Parade](rules/parade/) | 2-6 | 30 minutes | Naoki Homma | ⚠️ |
| [PARKS](rules/parks/) | 1-5 | 40-70 minutes | Henry Audubon | ❗ |
| [Patchwork](rules/patchwork/) | 2 | 15-30 minutes | Uwe Rosenberg | ✅ |
| [Paths of Glory](rules/paths-of-glory/) | 2 | 360-480 minutes | Ted Raicer | ❗ |
| [Pax Pamir: Second Edition](rules/pax-pamir-second-edition/) | 1-5 | 45-120 min | Cole Wehrle | ✅ |
| [Pax Romana](rules/pax-romana/) | 2-4 | 360-600 minutes | Richard H. Berg | ❗ |
| [Pay Day](rules/pay-day/) | 2-4 | 60-120 minutes | Paul J. Gruen | ⚠️ |
| [Peek-a-Mouse](rules/peek-a-mouse/) | 2-6 | 15-20 minutes | Emilie Gleason, Yohan Servais | ⚠️ |
| [Peg Solitaire](rules/peg-solitaire/) | 1 | 10-30 minutes | Uncredited (traditional) | ⚠️ |
| [Pegity](rules/pegity/) | 2-4 | 15-30 minutes | Uncredited | ⚠️ |
| [Pelican Cove](rules/pelican-cove/) | 1-5 | 30 minutes | Lauge Luchau | ⚠️ |
| [Pendulum](rules/pendulum/) | 1-5 | 60-90 minutes | Travis Jones | ❗ |
| [Pentago](rules/pentago/) | 2 | 10-15 minutes | Tomas Floden | ✅ |
| [Pente](rules/pente/) | 2-4 | 30-60 minutes | Gary Gabrel | ⚠️ |
| [Pentominoes](rules/pentominoes/) | 1-2 | 15-30 minutes | Uncredited (traditional) | ❗ |
| [Perfect Words](rules/perfect-words/) | 2-6 | 30 minutes | Paul-Henri Argiot | ✅ |
| [Perfection](rules/perfection/) | 1+ | 5 minutes | Uncredited | ⚠️ |
| [Personal Preference](rules/personal-preference/) | 2-16 | 45 minutes | Don Carlston | ⚠️ |
| [Photosynthesis](rules/photosynthesis/) | 2-4 | 45-60 minutes | Hjalmar Hach | ✅ |
| [Phutball](rules/phutball/) | 2 | 30 minutes | Elwyn Berlekamp, John Horton Conway, Richard K. Guy | ⚠️ |
| [Pick & Pack](rules/pick-pack/) | 2-4 | 15-20 minutes | Gerhard Kodys | ⚠️ |
| [Pickomino](rules/pickomino/) | 2-7 | 20 minutes | Reiner Knizia | ✅ |
| [Pictionary](rules/pictionary/) | 3-16 | 30-60 minutes | Rob Angel | ⚠️ |
| [Pictureka!](rules/pictureka/) | 2-5 | 20-30 minutes | Arne Lauwers | ❗ |
| [Pictures](rules/pictures/) | 3-5 | 30 minutes | Christian Stollenberg, Daniela Stohr | ⚠️ |
| [Piece o' Cake](rules/piece-o-cake/) | 2-5 | 20 minutes | Jeffrey D. Allers | ✅ |
| [Piepmatz](rules/piepmatz/) | 2-4 | 30 minutes | Ben Pinchback, Matt Riddle | ❗ |
| [Pig](rules/pig/) | 2-10 | 15-30 minutes | Uncredited (traditional) | ⚠️ |
| [Pioneers](rules/pioneers/) | 2-4 | 60 minutes | Emanuele Ornella | ✅ |
| [Piou Piou](rules/piou-piou/) | 2-5 | 10 minutes | Thierry Chapeau | ⚠️ |
| [Piranha Pedro](rules/piranha-pedro/) | 2-6 | 30 minutes | Jens-Peter Schliemann | ⚠️ |
| [Pirate and Traveler](rules/pirate-and-traveler/) | 2-4 | 60 minutes | Uncredited | ⚠️ |
| [Pirate's Cove](rules/pirate-s-cove/) | 3-5 | 60-90 minutes | Daniel Stahl, Paul Randles | ✅ |
| [Pixie Queen](rules/pixie-queen/) | 2-5 | 75-90 minutes | Rudy Seuntjens | ❗ |
| [Pizza Box Football](rules/pizza-box-football/) | 2 | 5-60 minutes | Erik Smith | ❗ |
| [Pizza Theory](rules/pizza-theory/) | 2-3 | 15 minutes | Brian Powers, Greg Powers | ✅ |
| [Planet Steam](rules/planet-steam/) | 2-5 | 120-180 minutes | Heinz-Georg Thiemann | ❗ |
| [Pluckin' Pairs](rules/pluckin-pairs/) | 3-8 | 30 minutes | Stephen Glenn | ⚠️ |
| [Poison](rules/poison/) | 3-6 | 30 minutes | Reiner Knizia | ❗ |
| [Polarity](rules/polarity/) | 2 | 15-30 minutes | Douglas Seaton | ✅ |
| [Pole Position](rules/pole-position/) | 2-4 | 30 minutes | Uncredited | ❗ |
| [Polis: Fight for the Hegemony](rules/polis-fight-for-the-hegemony/) | 2 | 150 minutes | Fran Diaz | ❗ |
| [Ponte del Diavolo](rules/ponte-del-diavolo/) | 2 | 30 minutes | Martin Ebel | ✅ |
| [Pony Express](rules/pony-express/) | 2-5 | 45-60 minutes | Bruno Faidutti, Antoine Bauza | ⚠️ |
| [Potion Explosion](rules/potion-explosion/) | 2-4 | 30-60 minutes | Stefano Castelli, Andrea Crespi, Lorenzo Silva | ✅ |
| [Power Barons](rules/power-barons/) | 3-4 | 90 minutes | Uncredited (Milton Bradley) | ⚠️ |
| [Power Grid](rules/power-grid/) | 2-6 | 120 minutes | Friedemann Friese | ✅ |
| [Power Grid: Factory Manager](rules/power-grid-factory-manager/) | 2-5 | 60 minutes | Friedemann Friese | ❗ |
| [Powerboats](rules/powerboats/) | 2-6 | 60 minutes | Corne van Moorsel | ✅ |
| [Powerline](rules/powerline/) | 1-6 | 45 minutes | Dirk Henn | ❗ |
| [Pretty Pretty Princess](rules/pretty-pretty-princess/) | 2-4 | 20 minutes | Uncredited | ⚠️ |
| [Prime Climb](rules/prime-climb/) | 2-4 | 10 minutes per player | Daniel Finkel | ⚠️ |
| [Primordial Soup](rules/primordial-soup/) | 3-4 | 120 minutes | Doris Matthaus, Frank Nestel | ❗ |
| [Probe](rules/probe/) | 2-4 | 45 minutes | Uncredited | ⚠️ |
| [Project L](rules/project-l/) | 1-4 | 30 minutes | Jan Soukal, Michal Mikes, Adam Spanel | ❗ |
| [Proteus](rules/proteus/) | 2 | 20-40 minutes | Francis Lalumiere | ⚠️ |
| [Pueblo](rules/pueblo/) | 2-4 | 60 min | Wolfgang Kramer, Michael Kiesling | ⚠️ |
| [Pursuit of Glory](rules/pursuit-of-glory/) | 2 | 360 min | Brad Stock, Brian Stock | ❗ |
| [Push a Monster](rules/push-a-monster/) | 2-4 | 15 min | Wolfgang Dirscherl, Manfred Reindl | ✅ |
| [Puzzle Strike: Bag of Chips](rules/puzzle-strike-bag-of-chips/) | 2-4 | 20-45 min | David Sirlin | ❗ |
| [Pylos](rules/pylos/) | 2 | 10 min | David G. Royffe | ⚠️ |
| [Pyramid of Pengqueen](rules/pyramid-of-pengqueen/) | 2-5 | 30-45 min | Marcel-Andre Casasola Merkle | ✅ |
| [PÜNCT](rules/p-nct/) | 2 | 30 min | Kris Burm | ✅ |

### Q

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [QE](rules/qe/) | 3-5 | 45 min | Gavin Birnbaum | ✅ |
| [Qin](rules/qin/) | 2-4 | 20-30 min | Reiner Knizia | ✅ |
| [Quacks & Co.: Quedlinburg Dash](rules/quacks-co-quedlinburg-dash/) | 2-4 | 25 min | Wolfgang Warsch | ✅ |
| [Quarriors!](rules/quarriors/) | 2-4 | 30 min | Mike Elliott, Eric M. Lang | ❗ |
| [Quarto](rules/quarto/) | 2 | 15 min | Blaise Muller | ✅ |
| [Qubic](rules/qubic/) | 2-3 | 15 min | Uncredited (Parker Brothers) | ⚠️ |
| [Quebec 1759](rules/quebec-1759/) | 2 | 60 min | Tom Dalgliesh | ⚠️ |
| [Queen's Necklace](rules/queen-s-necklace/) | 2-4 | 30-45 min | Bruno Cathala, Bruno Faidutti | ✅ |
| [Quest](rules/quest/) | 4-10 | 30 min | Don Eskridge | ⚠️ |
| [Quiddler](rules/quiddler/) | 1-8 | 30 min | Marsha J. Falco | ✅ |
| [Quixo](rules/quixo/) | 2-4 | 15 min | Thierry Chapeau | ✅ |
| [Quod](rules/quod/) | 2-4 | 20 min | G. Keith Still | ⚠️ |
| [Quoridor](rules/quoridor/) | 2-4 | 15 min | Mirko Marchesi | ⚠️ |
| [Qwirkle Cubes](rules/qwirkle-cubes/) | 2-4 | 45 min | Susan McKinley Ross | ⚠️ |

### R

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Ra](rules/ra/) | 2-5 | 45-60 min | Reiner Knizia | ✅ |
| [Race for the Galaxy](rules/race-for-the-galaxy/) | 2-4 | 30-60 min | Tom Lehmann | ✅ |
| [Raid on Iran](rules/raid-on-iran/) | 2 | 60-120 min | Steve Jackson | ⚠️ |
| [Raiders of the North Sea](rules/raiders-of-the-north-sea/) | 2-4 | 60-80 min | Shem Phillips | ❗ |
| [Raids](rules/raids/) | 2-4 | 40 min | Matthew Dunstan, Brett J. Gilbert | ❗ |
| [Rail Baron](rules/rail-baron/) | 2-6 | 180-360 min | Thomas F. Lehmann | ❗ |
| [Railways of the World](rules/railways-of-the-world/) | 2-6 | 120 min | Martin Wallace, Glenn Drover | ❗ |
| [Rajas of the Ganges](rules/rajas-of-the-ganges/) | 2-4 | 45-75 min | Inka Brand, Markus Brand | ❗ |
| [Ramses II](rules/ramses-ii/) | 2-4 | 20-30 min | Gunter Baars | ❗ |
| [Rapier & Dagger](rules/rapier-dagger/) | 2 | 30-60 min | Unknown | ⚠️ |
| [Raptor](rules/raptor/) | 2 | 25-30 min | Bruno Cathala, Bruno Faidutti | ✅ |
| [Rare Species](rules/rare-species/) | 2-4 | 30-45 min | Henry Russell | ❗ |
| [Rat Hot](rules/rat-hot/) | 2 | 15-20 min | Jacques Zeimet | ⚠️ |
| [Ratrace](rules/ratrace/) | 2-6 | 60-120 min | Alfons Rubbens | ⚠️ |
| [Rats of Wistar](rules/rats-of-wistar/) | 1-4 | 60-120 min | Simone Luciani, Danilo Sabia | ⚠️ |
| [RattleSnake](rules/rattlesnake/) | 2-4 | 10-15 min | Peter-Paul Joopen | ⚠️ |
| [Rattus](rules/rattus/) | 2-4 | 30-45 min | Henrik Berg, Ase Berg | ⚠️ |
| [Raumschach](rules/raumschach/) | 2 | 30-90 min | Ferdinand Maack | ⚠️ |
| [Rave](rules/rave/) | 2-6 | 45-90 min | Patrick Treloar | ❗ |
| [Razzia!](rules/razzia/) | 3-5 | 40-60 min | Reiner Knizia | ⚠️ |
| [Razzo Raketo](rules/razzo-raketo/) | 2-4 | 15-20 min | Christoph Cantzler | ⚠️ |
| [Ready Set Bet](rules/ready-set-bet/) | 2-9 | 45-60 min | John D. Clair | ✅ |
| [Realm of the Jade Goddess](rules/realm-of-the-jade-goddess/) | 2-4 | 60-90 min | Klaus Teuber | ⚠️ |
| [Rebirth](rules/rebirth/) | 2-4 | 45-60 min | Reiner Knizia | ⚠️ |
| [Red Notice: A Million or Prison](rules/red-notice/) | 2 | 30 min | Gautier de Cottreau, Baptiste Laurent | ✅ |
| [Red November](rules/red-november/) | 3-8 | 60-120 min | Bruno Faidutti, Jef Gontier | ⚠️ |
| [Red vs White vs Blue: A Russian Civil War 1918-1922](rules/red-vs-white-vs-blue-a-russian-civil-war-1918-1922/) | 2 | 120-180 min | Unknown | ⚠️ |
| [Reds!](rules/reds/) | 2 | 180-480 min | Ted Raicer | ⚠️ |
| [Reef Encounter](rules/reef-encounter/) | 2-4 | 90 min | Richard Breese | ⚠️ |
| [Reigns: The Council](rules/reigns-the-council/) | 3-6 | 30-60 min | Francois Alliot | ⚠️ |
| [Renfield](rules/renfield/) | 4-7 | 30-60 min | James Ernest | ⚠️ |
| [Renju](rules/renju/) | 2 | 15-45 min | Traditional | ⚠️ |
| [Rent a Hero](rules/rent-a-hero/) | 3-5 | 20-30 min | Kuro | ⚠️ |
| [Replay Publishing](rules/replay-publishing/) | 1-2 | 60-120 min | Unknown | ⚠️ |
| [Republic of Rome](rules/republic-of-rome/) | 1-6 | 240-360 min | Richard H. Berg, Don Greenwood, Robert Haines | ⚠️ |
| [Res Arcana](rules/res-arcana/) | 2-4 | 20-60 min | Thomas Lehmann | ⚠️ |
| [Resan genom Sagoland](rules/resan-genom-sagoland/) | 1-4 | 20-30 min | Unknown | ⚠️ |
| [Rescue from the Hive](rules/rescue-from-the-hive/) | 1-2 | 60-120 min | Unknown | ⚠️ |
| [Resident Evil 2: The Board Game](rules/resident-evil-2-the-board-game/) | 1-4 | 90-120 min | Sherwin Matthews, Mat Hart | ⚠️ |
| [Return to Dark Tower](rules/return-to-dark-tower/) | 1-4 | 100-120 min | Tim Burrell-Saward, Noah Cohen, Brian Neff, Rob Daviau, Justin D. Jacobson, Isaac Childres | ⚠️ |
| [Revenge of the Dinosaurs](rules/revenge-of-the-dinosaurs/) | 2-5 | 20-30 min | Unknown | ⚠️ |
| [Revive](rules/revive/) | 1-4 | 90-120 min | Helge Meissner, Eilif Svensson, Kristian Amundsen Ostby, Anna Wermlund | ⚠️ |
| [Revolt On Antares](rules/revolt-on-antares/) | 2-4 | 60-90 min | Tom Moldvay | ⚠️ |
| [Revolver](rules/revolver/) | 2 | 30-60 min | Mark Chaplin | ⚠️ |
| [Rex: Final Days of an Empire](rules/rex-final-days-of-an-empire/) | 3-6 | 120-180 min | Bill Eberle, Jack Kittredge, Peter Olotka, Corey Konieczka, Christian T. Petersen | ⚠️ |
| [Rheinlander](rules/rheinl-nder/) | 3-5 | 45-60 min | Reiner Knizia | ⚠️ |
| [Rhino Hero](rules/rhino-hero/) | 2-5 | 5-15 min | Scott Frisco, Steven Strumpf | ✅ |
| [Rhino Hero: Super Battle](rules/rhino-hero-super-battle/) | 2-4 | 10-20 min | Scott Frisco, Steven Strumpf | ⚠️ |
| [Ribbit](rules/ribbit/) | 2-5 | 15-20 min | Reiner Knizia | ⚠️ |
| [Rich Uncle](rules/rich-uncle/) | 2-4 | 30-60 min | Unknown | ⚠️ |
| [Richard III: The Wars of the Roses](rules/richard-iii-the-wars-of-the-roses/) | 2 | 90-120 min | Tom Dalgliesh, Jerry Taylor | ⚠️ |
| [Richthofen's War](rules/richthofen-s-war/) | 2 | 60-180 min | Randall C. Reed | ⚠️ |
| [Ricochet Robots](rules/ricochet-robots/) | 2-99 | 30-60 min | Alex Randolph | ⚠️ |
| [Riddle of the Ring](rules/riddle-of-the-ring/) | 2-8 | 60-120 min | Tim Olsen | ⚠️ |
| [Riff Raff](rules/riff-raff/) | 2-4 | 30 min | Christoph Cantzler | ⚠️ |
| [Ringel-Rangel](rules/ringel-rangel/) | 2-4 | 20 min | Unknown | ❗ |
| [Ringwraiths](rules/ringwraiths/) | 2-4 | 60 min | Unknown | ⚠️ |
| [Rise and Decline of the Third Reich](rules/rise-and-decline-of-the-third-reich/) | 2-6 | 480+ min | John Prados | ⚠️ |
| [Rise of Augustus](rules/rise-of-augustus/) | 2-6 | 30 min | Paolo Mori | ⚠️ |
| [Rise!](rules/rise/) | 2 | 20 min | Jeremy Lennert | ⚠️ |
| [Risk](rules/risk/) | 2-6 | 120 min | Albert Lamorisse, Michael I. Levin | ⚠️ |
| [Risk 2210 A.D.](rules/risk-2210-a-d/) | 2-5 | 240 min | Rob Daviau, Craig Van Ness | ⚠️ |
| [Risk Godstorm](rules/risk-godstorm/) | 2-5 | 120-240 min | Mike Selinker | ⚠️ |
| [Risk Legacy](rules/risk-legacy/) | 3-5 | 60 min | Rob Daviau, Chris Dupuis | ⚠️ |
| [Rithmomachia](rules/rithmomachia/) | 2 | 60 min | Unknown (traditional) | ⚠️ |
| [Ritual](rules/ritual/) | 2-4 | 20-40 min | Unknown | ⚠️ |
| [River Dragons](rules/river-dragons/) | 2-6 | 30-45 min | Roberto Fraga | ⚠️ |
| [Rivers, Roads & Rails](rules/rivers-roads-rails/) | 1-8 | 15 min | Unknown | ⚠️ |
| [Roads & Boats](rules/roads-boats/) | 1-4 | 240 min | Jeroen Doumen, Joris Wiersinga | ⚠️ |
| [Robinson Crusoe: Adventures on the Cursed Island](rules/robinson-crusoe-adventures-on-the-cursed-island/) | 1-4 | 60-120 min | Ignacy Trzewiczek | ⚠️ |
| [RoboDerby: Express](rules/roboderby-express/) | 2 | 15-30 min | Clint Herron | ⚠️ |
| [RoboRally](rules/roborally/) | 2-6 | 20-120 min | Richard Garfield | ⚠️ |
| [Robots!](rules/robots/) | 2 | 30-45 min | Steve Jackson | ⚠️ |
| [Rock Island](rules/rock-island/) | 2-4 | 45 min | Knut-Michael Wolf | ⚠️ |
| [Rocketville](rules/rocketville/) | 3-5 | 45 min | Richard Garfield | ⚠️ |
| [Rococo](rules/rococo/) | 2-5 | 60-120 min | Matthias Cramer, Stefan Malz, Louis Malz | ⚠️ |
| [Rogue Trooper](rules/rogue-trooper/) | 2-6 | 120 min | Richard Halliwell | ❗ |
| [Roll For It!](rules/roll-for-it/) | 2-4 | 15-30 min | Chris Leder | ⚠️ |
| [Roll Through the Ages: The Bronze Age](rules/roll-through-the-ages-the-bronze-age/) | 1-4 | 30 min | Matt Leacock | ⚠️ |
| [Roller Coaster Hippo](rules/roller-coaster-hippo/) | 3-6 | 30-60 min | Unknown | ⚠️ |
| [RollerCoaster Tycoon](rules/rollercoaster-tycoon/) | 2-4 | 45-60 min | Rob Daviau | ⚠️ |
| [Rolling Heights](rules/rolling-heights/) | 1-4 | 60-90 min | John D. Clair | ⚠️ |
| [Rolling Stock](rules/rolling-stock/) | 2-6 | 120-240 min | Bjorn Rabenstein | ⚠️ |
| [Rome at War Series](rules/rome-at-war-series/) | 2 | 120-240 min | David Glantz | ❗ |
| [Rommel's Panzers](rules/rommel-s-panzers/) | 2 | 30-60 min | Roger Damon | ⚠️ |
| [Roope-Seta Liikemiespeli](rules/roope-set-liikemiespeli/) | 2-4 | 45-60 min | Unknown | ❗ |
| [Root](rules/root/) | 2-4 | 60-90 min | Cole Wehrle | ✅ |
| [Royal Game of Ur](rules/royal-game-of-ur/) | 2 | 20 min | Unknown (ancient) | ⚠️ |
| [RSVP](rules/rsvp/) | 2 | 30 min | Unknown | ⚠️ |
| [Rubik's Flip](rules/rubik-s-flip/) | 2 | 10-15 min | Unknown | ⚠️ |
| [Rubik's Puzzle Match](rules/rubik-s-puzzle-match/) | 2 | 5-10 min | Erno Rubik | ⚠️ |
| [Rum & Pirates](rules/rum-pirates/) | 2-5 | 60-75 min | Stefan Feld | ⚠️ |
| [Rumis](rules/rumis/) | 2-4 | 30 min | Stefan Kogl | ⚠️ |
| [Rummikub](rules/rummikub/) | 2-4 | 60 min | Ephraim Hertzano | ⚠️ |
| [Rummoli](rules/rummoli/) | 2-8 | 45 min | Unknown | ⚠️ |
| [Runebound](rules/runebound/) | 2-4 | 120-180 min | Lukas Litzsinger | ⚠️ |
| [Runewars](rules/runewars/) | 2-4 | 180-240 min | Corey Konieczka | ⚠️ |
| [Russian draughts](rules/russian-draughts/) | 2 | 15-30 min | Traditional | ⚠️ |
| [Russian Railroads](rules/russian-railroads/) | 2-4 | 90-120 min | Helmut Ohley, Leonhard Orgler | ⚠️ |
| [RWBY: Combat Ready](rules/rwby-combat-ready/) | 2-4 | 60-120 min | Bryan Pope | ⚠️ |

### S

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Sabika](rules/sabika/) | 1-4 | 60-120 min | German P. Millan | ⚠️ |
| [Saboteur: The Dark Cave](rules/saboteur-the-dark-cave/) | 2-8 | 45 min | Frederic Moyersoen | ⚠️ |
| [Saboteur: The Duel](rules/saboteur-the-duel/) | 1-2 | 30 min | Frederic Moyersoen | ⚠️ |
| [Saboteur: The Lost Mines](rules/saboteur-the-lost-mines/) | 3-9 | 30-60 min | Frederic Moyersoen | ⚠️ |
| [Safari Jack](rules/safari-jack/) | 2-4 | 30 min | Unknown | ❗ |
| [Saga](rules/saga/) | 2 | 60-120 min | Alex Buchel | ⚠️ |
| [Sagrada](rules/sagrada/) | 1-4 | 30-45 min | Adrian Adamescu, Daryl Andrews | ⚠️ |
| [Sailor Moon Collectible Card Game](rules/sailor-moon-collectible-card-game/) | 2 | 30-60 min | Mark C. MacKinnon | ⚠️ |
| [Saint Petersburg](rules/saint-petersburg/) | 2-4 | 45-60 min | Michael Tummelhofer | ⚠️ |
| [Saipan: Conquest of the Marianas, June 1944](rules/saipan-conquest-of-the-marianas-june-1944/) | 2 | 120-180 min | Jim Dunnigan | ⚠️ |
| [Salamanca](rules/salamanca/) | 2-5 | 45-60 min | Stefan Dorra | ⚠️ |
| [Salta](rules/salta/) | 2 | 30-60 min | Konrad Heinrich Buttgenbach | ⚠️ |
| [Samsara](rules/samsara/) | 2-4 | 60-90 min | Sylas | ⚠️ |
| [Samurai](rules/samurai/) | 2-4 | 30-60 min | Reiner Knizia | ⚠️ |
| [Samurai Blades](rules/samurai-blades/) | 2-6 | 60-120 min | Peter O'Toole, Alan Paull | ⚠️ |
| [Samurai Spirit](rules/samurai-spirit/) | 1-7 | 20-45 min | Antoine Bauza | ⚠️ |
| [San Juan](rules/san-juan/) | 2-4 | 45-60 min | Andreas Seyfarth | ⚠️ |
| [San Marco](rules/san-marco/) | 3-4 | 60-90 min | Alan R. Moon, Aaron Weissblum | ⚠️ |
| [Sanctuary](rules/sanctuary/) | 2-6 | 60-90 min | Bill Fawcett | ❗ |
| [Sandwich](rules/sandwich/) | 3-6 | 30 min | Henri Kermarrec | ⚠️ |
| [Sankore: The Pride of Mansa Musa](rules/sankor-the-pride-of-mansa-musa/) | 1-4 | 150-180 min | Fabio Lopiano, Mandela Fernandez-Grandon | ⚠️ |
| [SANQI](rules/sanqi/) | 2 | 15-30 min | L. Lynn Smith | ⚠️ |
| [Santa Cruz](rules/santa-cruz/) | 2-4 | 45 min | Marcel-Andre Casasola Merkle | ⚠️ |
| [Santorini](rules/santorini/) | 2-4 | 20 min | Gord! | ⚠️ |
| [Santy Anno](rules/santy-anno/) | 3-8 | 30 min | Carlo A. Rossi | ⚠️ |
| [Satori](rules/satori/) | 1-4 | 25-100 min | Paco Yanez | ⚠️ |
| [Sauerbaum](rules/sauerbaum/) | 3-7 | 30-45 min | Unknown | ⚠️ |
| [Savannah Cafe](rules/savannah-caf/) | 2-5 | 30 min | Henri Kermarrec | ⚠️ |
| [Save Doctor Lucky](rules/save-doctor-lucky/) | 3-7 | 20-40 min | James Ernest | ⚠️ |
| [Savernake Forest](rules/savernake-forest/) | 2-4 | 30-45 min | Ruben Monteiro | ⚠️ |
| [Schotten Totten](rules/schotten-totten/) | 2 | 30 min | Reiner Knizia | ⚠️ |
| [Scotland Yard](rules/scotland-yard/) | 2-6 | 45-60 min | Manfred Burggraf, Dorothy Garrels, Wolf Hoermann, Fritz Ifland, Werner Scheerer, Werner Schlegel | ⚠️ |
| [Scythe](rules/scythe/) | 1-5 | 90-115 min | Jamey Stegmaier | ✅ |
| [SETI: Search for Extraterrestrial Intelligence](rules/seti-search-for-extraterrestrial-intelligence/) | 1-4 | 90-150 min | Tomas Holek | ⚠️ |
| [Sheriff of Nottingham](rules/sheriff-of-nottingham/) | 3-5 | 60 min | Sergio Halaban, Andre Zatz | ⚠️ |
| [Sherlock Holmes: Consulting Detective](rules/sherlock-holmes-consulting-detective/) | 1-8 | 60-120 min | Raymond Edwards, Suzanne Goldberg, Gary Grady | ⚠️ |
| [Sid Meier's Civilization: The Card Game](rules/civilization-the-card-game/) | 2-4 | 30-60 min | Uncredited | ⚠️ |
| [Sidereal Confluence: Trading and Negotiation in the Elysian Quadrant](rules/sidereal-confluence/) | 4–9 | 120 minutes | Tauceti Deichmann | ✅ |
| [Sky Team](rules/sky-team/) | 2 | 20 min | Luc Remond | ⚠️ |
| [Sleeping Gods](rules/sleeping-gods/) | 1-4 | 60-1200 min (campaign) | Ryan Laukat | ⚠️ |
| [So Clover!](rules/so-clover/) | 3-6 | 30 min | François Romain | ✅ |
| [Solstis](rules/solstis/) | 1-2 | 15 min | Bruno Cathala, Corentin Lebrat | ⚠️ |
| [Speakeasy](rules/speakeasy/) | 1-4 | 90-120 min | Vital Lacerda | ⚠️ |
| [Spirit Island](rules/spirit-island/) | 1–4 | 90–120 minutes | R. Eric Reuss | ⚠️ |
| [Splendor](rules/splendor/) | 2-4 | 30 min | Marc Andre | ✅ |
| [Star Wars: Imperial Assault](rules/star-wars-imperial-assault/) | 2-5 | 60-120 min | Justin Kemppainen, Corey Konieczka, Jonathan Ying | ⚠️ |
| [Star Wars: Rebellion](rules/star-wars-rebellion/) | 2-4 | 180-240 min | Corey Konieczka | ⚠️ |
| [Star Wars: The Deckbuilding Game](rules/star-wars-the-deckbuilding-game/) | 2 | 30 min | Caleb Grace | ✅ |
| [Summoner Wars (Second Edition)](rules/summoner-wars-second-edition/) | 2 | 40-60 min | Colby Dauch | ⚠️ |
| [Sushi Go!](rules/sushi-go/) | 2-5 | 20 min | Phil Walker-Harding | ✅ |

### T

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Taj Mahal](rules/taj-mahal/) | 3-5 | 75-100 min | Reiner Knizia | ⚠️ |
| [Terra Mystica](rules/terra-mystica/) | 2-5 | 60-150 min | Jens Drogemuller, Helge Ostertag | ⚠️ |
| [Terraforming Mars](rules/terraforming-mars/) | 1-5 | 120 min | Jacob Fryxelius | ⚠️ |
| [The Crew: The Quest for Planet Nine](rules/the-crew-the-quest-for-planet-nine/) | 2-5 | 20 min | Thomas Sing | ⚠️ |
| [The Gallerist](rules/the-gallerist/) | 1-4 | 120 min | Vital Lacerda | ⚠️ |
| [The Guild of Merchant Explorers](rules/the-guild-of-merchant-explorers/) | 1-4 | 45 min | Matthew Dunstan, Brett J. Gilbert | ⚠️ |
| [The King Is Dead: Second Edition](rules/the-king-is-dead-second-edition/) | 2-4 | 30-45 min | Peer Sylvester | ✅ |
| [The Omega Virus](rules/the-omega-virus/) | 1-4 | 60 minutes | Joe Huber | ⚠️ |
| [The Oregon Trail Card Game](rules/the-oregon-trail-card-game/) | 2-6 | 30 minutes | Pressman Toy | ✅ |
| [The Princes of Florence](rules/the-princes-of-florence/) | 3-5 | 75-100 minutes | Richard Ulrich, Wolfgang Kramer | ❗ |
| [The Quacks of Quedlinburg](rules/the-quacks-of-quedlinburg/) | 2-4 | 45 min | Wolfgang Warsch | ✅ |
| ↳ [The Quacks of Quedlinburg: The Alchemists](rules/the-quacks-of-quedlinburg-the-alchemists/) | 2-4 | 45 min | Wolfgang Warsch | ⚠️ |
| ↳ [The Quacks of Quedlinburg: The Herb Witches](rules/the-quacks-of-quedlinburg-the-herb-witches/) | 2-5 | 45 min | Wolfgang Warsch | ⚠️ |
| [The Quest for El Dorado](rules/the-quest-for-el-dorado/) | 2-4 | 30-60 min | Reiner Knizia | ✅ |
| [The Voyages of Marco Polo](rules/the-voyages-of-marco-polo/) | 2-4 | 40-100 min | Simone Luciani, Daniele Tascini | ⚠️ |
| [The White Castle](rules/the-white-castle/) | 1-4 | 80 min | Sheila Santos, Israel Cendrero | ⚠️ |
| [Through the Ages: A New Story of Civilization](rules/through-the-ages-a-new-story-of-civilization/) | 2-4 | 120-240 min | Vlaada Chvatil | ⚠️ |
| [Through the Ages: A Story of Civilization](rules/through-the-ages-a-story-of-civilization/) | 2-4 | 240 min | Vlaada Chvatil | ⚠️ |
| [Thunder Road: Vendetta](rules/thunder-road-vendetta/) | 2-4 | 60-90 min | Rob Daviau, Noah Cohen, Brian Neff | ⚠️ |
| [Thurn and Taxis](rules/thurn-and-taxis/) | 2-4 | 60 min | Karen Seyfarth, Andreas Seyfarth | ⚠️ |
| [Ticket to Ride](rules/ticket-to-ride/) | 2-5 | 30-60 min | Alan R. Moon | ✅ |
| [Ticket to Ride Legacy: Legends of the West](rules/ticket-to-ride-legacy-legends-of-the-west/) | 2-5 | 20-90 min | Rob Daviau, Matt Leacock, Alan R. Moon | ⚠️ |
| [Ticket to Ride: Europe](rules/ticket-to-ride-europe/) | 2-5 | 30-60 min | Alan R. Moon | ⚠️ |
| [Tikal](rules/tikal/) | 2-4 | 90 min | Wolfgang Kramer, Michael Kiesling | ⚠️ |
| [Tiny Towns](rules/tiny-towns/) | 1-6 | 45-60 min | Peter McPherson | ⚠️ |
| [Too Many Bones](rules/too-many-bones/) | 1-4 | 60-120 min | Josh J. Carlson, Adam Carlson | ⚠️ |
| [Top Secret Spies](rules/top-secret-spies/) | 2-7 | 30-45 min | Wolfgang Kramer | ⚠️ |
| [Torres](rules/torres/) | 2-4 | 60 min | Wolfgang Kramer, Michael Kiesling | ⚠️ |
| [Trajan](rules/trajan/) | 2-4 | 60-120 min | Stefan Feld | ⚠️ |
| [Turing Machine](rules/turing-machine/) | 1-4 | 20 min | Fabien Gridel, Yoann Levet | ⚠️ |
| [Twilight Struggle](rules/twilight-struggle/) | 2 | 120-180 min | Ananda Gupta, Jason Matthews | ⚠️ |
| [Tzolk'in: The Mayan Calendar](rules/tzolk-in-the-mayan-calendar/) | 2-4 | 90 min | Simone Luciani, Daniele Tascini | ⚠️ |

### U

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Um Reifenbreite](rules/um-reifenbreite/) | 2-4 | 60 min | Rob Bontenbal | ⚠️ |
| [Under Falling Skies](rules/under-falling-skies/) | 1 | 20-40 min | Tomas Uhlir | ⚠️ |
| [Unmatched: Battle of Legends, Volume One](rules/unmatched/) | 2 (standard duel; optional 3–4 player team mode excluded) | 20–40 min | Rob Daviau, Justin D. Jacobson | ✅ |

### V

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Villa Paletti](rules/villa-paletti/) | 2-4 | 30 min | Bill Payne | ⚠️ |
| [Village](rules/village/) | 2-4 | 60-90 min | Inka Brand, Markus Brand | ⚠️ |
| [Viticulture](rules/viticulture/) | 1-6 | 45-90 min | Jamey Stegmaier, Alan Stone | ⚠️ |

### W

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Wandering Towers](rules/wandering-towers/) | 2-6 | 30 min | Wolfgang Dirscherl, Michael Kiesling | ⚠️ |
| [War of the Ring](rules/war-of-the-ring/) | 2-4 | 150-180 min | Roberto Di Meglio, Marco Maggi, Francesco Nepitello | ⚠️ |
| [Watergate](rules/watergate/) | 2 | 30-60 min | Matthias Cramer | ✅ |
| [Wingspan](rules/wingspan/) | 1-5 | 40-70 min | Elizabeth Hargrave | ⚠️ |
| [World Wonders](rules/world-wonders/) | 1-5 | 40-75 min | Zein Okko | ⚠️ |

### Z

| Game | Players | Time | Designer | Status |
|------|---------|------|----------|--------|
| [Zenith](rules/zenith/) | 2 | 30 min | David Bernal | ⚠️ |
| [Zombicide](rules/zombicide/) | 1-6 | 20-180 min | Raphaël Guiton, Jean-Baptiste Lullien, Nicolas Raoult | ✅ |
| [Zooloretto](rules/zooloretto/) | 2-5 | 45 min | Michael Schacht | ⚠️ |

*{{ site.time | date: "%B %Y" }} · {{ site.pages | where_exp: "p", "p.path contains 'rules/'" | size }} games available*
