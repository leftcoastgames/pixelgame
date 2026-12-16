# GAME DESIGN DOCUMENT: LUCRETIA: WHIMSICAL MAINTENANCE

## I. CORE VISION

**Lucretia: Whimsical Maintenance** is a 2D side-scrolling platformer inspired by *Kirby* and *Yoshi’s Story*, driven by aggressive visual dissonance and physical comedy. The player controls Lucretia, a deeply goth, profoundly annoyed witch who acts as the reluctant municipal maintenance worker for an oppressively saccharine universe.

There is no ancient evil to defeat; there are only mundane, catastrophic inconveniences caused by too much cuteness. The game is breezy, accessible, and momentum-based, prioritizing player expression through a layered movement system and comedic, dialogue-free storytelling.

---

## II. STORY & TONE

### The Protagonist: Lucretia
A goth witch who just wants to listen to deafening metal and sit in her dark tower. She is not a villain, but she is perpetually annoyed. She treats saving the world with the same enthusiasm as an IT worker resetting a password for the tenth time.

### The Narrative Hook
The universe runs on Whimsy, and Whimsy requires constant, tedious upkeep. Lucretia is contracted by the "Department of Whimsical Maintenance" to fix mundane overflows.

### The Opening Cutscene (Dialogue-Free)
1.  **Exterior:** A dazzling, blindingly cute world with a smiling sun and singing birds.
2.  **Interior:** Pan into a crooked, black iron tower. Lucretia is relaxing in a skull armchair. A single ray of sunshine pierces her blackout curtains. She hisses, kicks the wall, and the curtains snap shut.
3.  **The Joke:** She puts on spiked headphones. Blistering death metal plays. Suddenly, a beige, 1990s CRT monitor in the corner flickers to life with a loud, mundane *BRRRING*.
4.  **The Work Order:** The screen displays a clunky MS-DOS interface: `TICKET #8472: ZONE PASTORAL PATCH - UNCONTROLLED ROOT VEGETABLE PROLIFERATION - STATUS: OVERDUE`.
5.  **Departure:** Lucretia stares, eye twitching. She sighs, grabs her broom, and opens the heavy wooden door, silhouetted against the blinding cuteness. She flies out. Title Card.

### Storytelling Method: Visual Vignettes
All cutscenes are short, slapstick visual beats using in-game sprites. No dialogue. Comedy arises from Lucretia reacting to cute things (e.g., angrily ripping off a cheerleader pom-pom after a level, or a cute NPC handing her a passive-aggressive sticky note).

### The "Evil Castle" Hub
Lucretia's gloomy, spiked castle sits in the center of the overworld. The cute NPCs treat it like the lair of a dark overlord, but it's actually just her messy apartment. It serves as the game's hub, where found "Goth Accessories" replace the "cheer-up" items the Whimsical Department has forced into her home.

---

## III. GAMEPLAY

### Core Philosophy: Layered Movement
The game is breezy and accessible. The player should never feel stuck, but skillful play is rewarded with incredible speed and momentum.

**The Movement Hierarchy:**
1.  **Flight (The Safety Net):** Spawn a broomstick. Press jump to ascend (Flappy Bird style). Infinite, easy, but very slow. Prevents falling into death pits.
2.  **The Lasso (Skill Expression):** The default state. Shoots a black tentacle/lasso.
    *   *Yank:* Attach to a wall to pull Lucretia towards it (functions as an air-dash, limited by geometry).
    *   *Swing:* Click and hold to swing from anchor points with momentum (Super Castlevania style). Faster than flying, requires geometry.
    *   *Combat:* Grab enemies. Click again to throw them (enemies spin helplessly with unique flailing animations). Right-click to absorb their power.

### The Power System
When Lucretia absorbs an enemy, she gains a power but **loses her Lasso**. Every power forces her into a humiliatingly cute costume. Each power introduces a new movement verb, offering faster/more versatile traversal than flight, but with specific limitations (ammo, geometry, resource management).

**The Six Powers:**

**1. Pogo Stick** (The Baseline)
*   **Aesthetic:** Gingham sundress, petticoat, combat boots. Stick squeaks on impact.
*   **Mechanic:** Down-thrust bounce (DuckTales/Shovel Knight). Massive vertical boost, maintains speed. Limited by enemy placement.
*   **Puzzles:** Pogo off sleeping guards without waking them; chain-bounce on a heavy button to keep a timed door open.

**2. Cherry Bombs** (The Ranged Explosive)
*   **Aesthetic:** Magenta cheerleader outfit, wrist pom-poms. Bombs are wrapped presents.
*   **Mechanic:** Aimed throws (mouse/right stick). 4 charges, recharge on ground. Detonating at feet = Bomb Jump.
*   **Puzzles:** Lob over shields; toss into gaps to hit switches; bomb-jump up timed shafts.

**3. Umbrella** (The Glider)
*   **Aesthetic:** Oversized yellow raincoat, galoshes. Umbrella handle is a duck.
*   **Mechanic:** Slow fall. Catching updrafts launches her vertically.
*   **Puzzles:** Block lethal pink syrup rain; ride wind currents that are too strong for flight.

**4. Roller Skates** (The Speedster)
*   **Aesthetic:** 80s neon aerobics gear, leg warmers, sideways baseball cap over witch hat.
*   **Mechanic:** Momentum dash. Infinite speed on flat ground. Run up walls/ceilings if fast enough. Terrible aerial control.
*   **Puzzles:** Sonic-style loop-de-loops; dash across instantly crumbling platforms.

**5. Yo-Yo** (The Grapple Replacement)
*   **Aesthetic:** Baggy pastel cargo pants, cropped baby-blue hoodie.
*   **Mechanic:** Grapple swing on specific "Yo-Yo pegs" (stars). Pull items toward you.
*   **Puzzles:** Retrieve keys from trapped alcoves; pendulum swing across ceilings over spike floors.

**6. Surfer** (The Water Dash)
*   **Aesthetic:** Hot-pink wetsuit, seashell braids. Surfboard is a flamingo pool floatie.
*   **Mechanic:** High-speed horizontal dash across surfaces (including water). Lasts 2 seconds.
*   **Puzzles:** Surf across surfaces of coffee/rivers; bridge gaps with temporary water streams; extinguish fire walls.

---

## IV. LEVEL DESIGN

### Structure: Mini-Metroidvania / Yoshi's Story Style
*   **Worlds:** 6 distinct biomes, each with 5-6 explorable levels.
*   **Critical Path:** Can be completed using only Lasso and Flight. Requires basic platforming and enemy clearing.
*   **Secret Pads:** Hidden areas requiring a specific power to enter. Once inside, the room/corridor features puzzles specifically designed for that power's verb.
*   **Replayability:** Levels are easily accessible from the overworld. Players return with new powers to access secret pads.
*   **Collectibles:** Goth Accessories (e.g., The Black Watering Can, The Chipped Skull Mug). Used to decorate the Evil Castle Hub.

### The Overworld
A crayon-drawn pastel map. Lucretia flies on her broomstick between zones. Secret areas appear as "tears" in the paper map, revealing dark cardboard underneath. Her broom has a clunky laptop strapped to it that pings with work orders.

### The Six Worlds (Cozy Indie Tropes)

**World 1: Pastoral Patch (The Farming/Life Sim)**
*   **Theme:** *Stardew Valley/Animal Crossing*. Turnips, picket fences, wheelbarrows.
*   **Maintenance Issue:** Soil is *too* fertile; hyper-growth is choking the land.
*   **Mini-Boss:** The Overripe Tomato (Prune it by pogoing to deflate it).
*   **Main Boss:** The Combine Harvester (Dodge threshers, bomb-jump to hit the emergency STOP button on its roof).

**World 2: The Aesthetic Abode (The Interior Design Sim)**
*   **Theme:** *Unpacking/House Flipper*. Floral wallpaper, roombas, knick-knacks.
*   **Maintenance Issue:** Clutter crisis. Too many deliveries, feng shui is ruined.
*   **Mini-Boss:** The Roomba of Theseus (Lasso its charging dock into its path).
*   **Main Boss:** The Feng Shui Fiasco (A floating chandelier of ugly furniture. Yo-Yo pieces off it into a donation bin).

**World 3: Café Caffeinate (The Coffee Shop Management Sim)**
*   **Theme:** *Coffee Talk*. Chalkboards, steam, pastries, espresso machines.
*   **Maintenance Issue:** Over-pressurized machines, pastries expanding out of control.
*   **Mini-Boss:** The Cappuccino Golem (Block foam with Umbrella, poke to pop).
*   **Main Boss:** Barista Bot 9000 (Roller skate up countertops, drop-kick the DECAFE button on its back).

**World 4: The Ponderous Path (The Walking Simulator)**
*   **Theme:** *Journey/A Short Hike*. Watercolor landscapes, cloaked figures, deep snow.
*   **Maintenance Issue:** The wind stopped, stagnating thoughts and blocking paths.
*   **Mini-Boss:** The Origami Crane Swarm (Umbrella ride the updrafts to the center, lasso the stamp).
*   **Main Boss:** The Postmaster Owl (Surf up the wind gusts it yawns at you, shove an alarm clock in its beak).

**World 5: Fluff & Fuzz Sanctuary (The Creature Collector)**
*   **Theme:** *Slime Rancher/Pokémon*. Gooey, round, squeaking creatures.
*   **Maintenance Issue:** Overpopulation. Ecosystem starvation, stampedes.
*   **Mini-Boss:** The Slime Conga Line (Pogo across their heads to reach the front).
*   **Main Boss:** Mamma Slime (Bomb open fruit pods, Pogo the food into her wailing mouth to feed her).

**World 6: The Pastel Platitudes (The Cozy Platformer)**
*   **Theme:** *Kirby/Yoshi*. Checkered hills, permanent rainbows, Waddle-Dee knockoffs. Self-aware meta-humor.
*   **Maintenance Issue:** The game is running out of memory. Cuteness assets are stacking, causing graphical glitches.
*   **Mini-Boss:** The Asset Flip (A jumbled mess of sprites; hit it when it loads in).
*   **Main Boss:** The Dev Console (A giant mouse cursor and UI textbox spawning cute obstacles. Yo-Yo the text box down, bomb the command line to force a reboot).
