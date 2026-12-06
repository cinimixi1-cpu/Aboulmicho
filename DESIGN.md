# فكّر يا ميشو — Game design (agreed 2026-12-06)

Source of truth for the next version. The game is one HTML file:
`app/src/main/assets/game/index.html` (with `chars/` and `faces/` beside it).
Pushing to `main` builds a signed APK and publishes it under Releases (`.github/workflows/build-apk.yml`).

## Already built (v3)
- Title screen (language buttons AR/EN/FR, start, social links), 4-panel story intro (family contest, last piece of knefeh), name + character select, house screen with rooms, stars and locks.
- Point-and-click rooms: tap to walk, tap objects, bag of up to 5 items, select item → use on object or combine with another item.
- Characters with perks/weaknesses:
  - Abou l Micho: reaches high places without a chair, opens jars bare-handed / walks slower.
  - Em el Micho: key items sparkle / every mistake counts double.
  - Micho: one free hint per room / lazy, first tap per room is refused.
  - Mimi: fastest walker / needs a stool for anything high.
- Escalating hints (gentle → Mimi angry "why didn't you focus the first time" → Em el Micho gives the answer), roasts at 3/6/9/12 mistakes, idle line after 20 s, "Why?" science explanation after each room.
- Settings: language, sound, back to rooms, story, reset progress. Progress saved in localStorage (`micho_v2`).
- Google Analytics G-7FS6VD9RSG (anonymous): app_open, start_pressed, story_skip/complete, character_select, room_start, room_complete, hint_used, game_complete, language_change, social_click, progress_reset.
- Social links: instagram.com/abou.l.micho, youtube.com/@aboulmicho, facebook.com/share/1JZseSeYUt/

## Next version: 6 levels, harder each time
Defaults agreed: questions are science + everyday life, for the whole family (10+). When time runs out, the level restarts (Em el Micho scolds, no full game over).

### Rules for every level
- Countdown timer in the HUD, with a story reason.
- Only 2 hints per level. Asking for a 3rd opens an A/B/C question: right → the hint + 20 s; wrong → −15 s and a roast from Mimi.
- Stars: ⭐ finished, ⭐ under half the time, ⭐ no hints.
- A/B/C questions are also used as locks (safe, box, shed) whose right answer gives a key/item.

### Levels
1. **الصالون 🕯️** — easy, 3:00 — "the candle is melting!". As now: chair → cupboard → glass → cover candle.
2. **المطبخ 🥚** — easy, 3:00 — "Em el Micho is coming back from the shop!". As now: jar + towel → salt → egg floats. First A/B/C question appears here (3rd hint).
3. **أوضة ميشو 💡** — medium, 2:30 — as now, but the toy box is locked by a question: "What conducts electricity? A) wood B) copper ✅ C) plastic" → opens → wire.
4. **الحمّام 🚿** — medium, 2:00 — NEW. Goal: find grandpa's box code. Someone wrote it on the mirror with a finger; it only shows with steam. Steps: close the window → turn on the water heater (question: "Water boils at? A) 50 B) 100 ✅ C) 200") → open hot water → mirror fogs, code appears → open the box. Traps: wiping the mirror with the towel erases it; the hair dryer dries it. Science: hot steam cools on the cold mirror and turns into droplets (condensation).
5. **السطح 🪣** — hard, 1:45 — NEW. Goal: lift the heavy paint bucket to the roof. Steps: toolbox locked by a question → wrench → take the wheel off the old bike → take the rope from the washing line → combine wheel + rope = pulley → hang it on the hook → pull. Order matters. Science: a pulley lets you pull down to lift up, which is easier.
6. **الجنينة 🌱** — hardest, 1:30 — NEW. Goal: the barrel water is dirty; filter it to water the tomatoes before they dry. Steps: scissors in the shed locked by a question → cut the bottle → layers in the RIGHT order: cloth at the bottom, sand, stones on top → pour. Wrong order = dirty water, redo. Science: each layer traps smaller dirt than the one before. Say clearly this water is for plants only, not for drinking.

Ending: knefeh reward by total stars (now out of 18).
