# GAME DESIGN DOCUMENT: LUCRETIA: WHIMSICAL MAINTENANCE - THE GARAGE YURI EXPANSION

## I. CORE VISION

The *Garbage Yuri* expansion introduces Clementine, a genki Magical Girl, as a permanent co-star to Lucretia’s tsundere goth witch. The expansion deepens the platforming puzzle design by introducing a dual-character tag-team system, while doubling down on the physical comedy of two women who are deeply, domestically in love, yet mutually convinced they are just "very economically efficient roommates."

The expansion adds 2 new worlds, 2 new powers, and fundamentally alters the game loop to accommodate single-player character swapping or two-player co-op, demanding players use both characters' movement verbs in tandem to navigate complex, multi-layered puzzles.

---

## II. CHARACTERS & THE "GARBAGE YURI" DYNAMIC

### Lucretia (The Dense Goth)
Firmly believes she is sharing her castle for purely economic reasons. Convinces herself that her "roommate" is just from a very handsy culture, and that tongue-kisses as greetings are simply a normal, platonic cultural exchange. Deep in the closet out of pure density.

### Clementine (The Woke Magical Girl)
Firmly believes she doesn't want to get married because "marriage is a heteronormative institution for boomers." She just wants to buy a house, have kids, and spend the rest of her life with the same person. So woke she simply cannot accept that she's just a cis, femme, monogamous lesbian.

### Visual Storytelling Rules
*   **No Dialogue.** All romantic denial is expressed through visual gags and body language.
*   **The Red Face Modulation:** When either character experiences a moment of acute romantic tension (which is constantly), their entire face sprite turns a flat, modulated red. This is easier than animating bespoke blushing sprites and funnier because of how abruptly it clips on.
*   **The Healing Kiss:** To share a health item, one character initiates a kiss. The receiver is *always* dramatically dipped backwards. After the animation, both characters stand up, faces modulated red, looking away from each other in embarrassment.
*   **Idle Animations:** Clementine rests her head on Lucretia’s shoulder; Lucretia huffs but doesn't move. Clementine tries to hold hands; Lucretia pulls away, then subtly links her pinky with Clementine’s.

### The Hub: The Castle Expansion
Lucretia’s gloomy tower now has a glaringly pastel, sparkly, magical-girl wing bolted onto the side. The Fridge is covered in Clementine's bubbly sticky notes (*"Made you bento! <3"*). If the camera peers into their bedroom windows, Clementine's canopy bed is untouched, while inside Lucretia's dark coffin-bed, there are clearly two lumps under the blankets.

---

## III. GAMEPLAY: THE TAG-TEAM SYSTEM

### Single Player: Swap & Detach
The player controls both characters. The "Active" girl stands in front, while the "Inactive" girl automatically follows and joins in her specialized movement.
*   **Swap:** Press a button to instantly swap control.
*   **Detach:** Press a button to park the Inactive girl on the spot. She will wait there until swapped back. This is essential for leaving Clementine on a weight-switch while Lucretia navigates a platforming challenge.

### Co-Op Play
Two players control the girls simultaneously. Puzzles are designed so that coordinating two different movement verbs at the same time yields maximum momentum.

### Returning Power Co-Op Variants
When the pair has different powers equipped, they can combine them:
1.  **Pogo + Any:** The non-Pogo player can stand on the Pogo-er's head, allowing them both to ride the stick at the same time.
2.  **Umbrella + Any:** The non-Umbrella player can grab onto the Umbrella user's legs, riding a wind current or drifting down slowly together.
3.  **Roller Skates + Any:** If the Skater runs past the other player at high speed, they will grab them and drag them along, flapping behind like a cape.
4.  **Yo-Yo + Any:** A swinging Yo-Yo line can be grabbed and ridden by the other player (Donkey Kong Country vine style), or crossed like a tightrope.
5.  **Surfer + Any:** The non-Surfer can jump on the surfboard as a passenger.
6.  **Cherry Bombs + Any:** One player can bomb-jump them both while the other player holds a different power needed for the landing.

---

## IV. NEW POWERS

When an enemy is absorbed, *both* girls lose their default attacks and gain the power. Lucretia gets the goth-adjacent version of the outfit; Clementine gets the hyper-cute version.

### 1. The Magnet (Attract & Repel)
*   **Aesthetic:** Cute lab coats, thick glasses, and magnets shaped like horseshoes with bows. Lucretia scowls behind her glasses; Clementine pushes hers up with a sparkly finger.
*   **Mechanic:** Toggle polarity.
    *   **Blue (Attract):** Stick to metal walls and ceilings, allowing walking on any metallic surface.
    *   **Red (Repel):** Blast away from metal surfaces, giving a massive horizontal or vertical boost.
*   **Co-op Variant: The Slingshot.** Player 1 stands on a metal floor and sets polarity to Red. Player 2 (using the Yo-Yo) grapples onto Player 1. Player 1 jumps, triggering the Red repulsion, launching them both horizontally at mach speed while tethered, allowing them to swing across massive chasms.

### 2. The Jackhammer (Burrow)
*   **Aesthetic:** Construction worker overalls with a daisy on the hard hat. Lucretia wears hers with a black turtleneck underneath; Clementine's overalls are pastel.
*   **Mechanic:** Dig straight down or diagonally through soft dirt/soil/porous rock. Can bury underground (invulnerable but slow) and pop up under enemies to damage them.
*   **Co-op Variant: The Subterranean Express.** Player 1 drills a tunnel through a massive dirt wall. Player 2 (using the Surfer power) immediately surfs through the freshly dug, collapsing tunnel, maintaining their momentum to hit a jump pad on the other side before the dirt closes back up.

---

## V. LEVEL DESIGN: THE NEW WORLDS

Both new worlds feature 8 levels each, with a midpoint Mini-Boss and a Main Boss. The level design heavily features metal surfaces (for the Magnet) and soft dirt pockets (for the Jackhammer), often requiring the player to Detach one character to hold a spot while the other excavates a path.

### World 7: The Crystal Coven (The Wellness Retreat / Spa Sim)
*   **Theme:** Lofi Girl, Assemble with Care, Yoga apps. Ambient sounds, giant crystals, yoga mats, and excessive incense.
*   **Maintenance Issue:** The healing crystals have overgrown into impassable, spiky barriers, and the ambient "calming" noise has reached deafening, reality-bending volumes.
*   **Enemies:** Floating incense clouds that suffocate you, aggressively meditating yoga gurus that reflect projectiles, crystal shards.
*   **Mini-Boss: The Singing Bowl Guru.** A massive, cross-legged guru sitting inside a giant metal singing bowl. He resonates, creating a shockwave that pushes you away. You must use the **Magnet's** Blue polarity to stick to the rim of the bowl, avoid the shockwave, and drop bombs into his lap.
*   **Main Boss: The Deep Breath.** A literal giant wind monster made of pastel incense smoke. It blows gale-force winds and summons crystal pillars. You must use the **Jackhammer** to burrow under the crystal pillars to avoid the wind, then pop up and use the **Magnet's** Red polarity to launch yourself off the metal floor straight into the monster's core.
*   **Co-op Vignette:** They are forced into a couples' yoga pose (the trust fall lean). Clementine leans back with complete, unbothered faith, eyes closed and smiling. Lucretia is sweating bullets, holding Clementine up, face modulated entirely red, furiously looking around to make sure no one is watching this deeply un-goth display of trust.

### World 8: The Alchemist's Apothecary (The Potion Brewing Sim)
*   **Theme:** Potion Permit, Wytchwood. Mortar and pestles, bubbling cauldrons, ingredient gathering, and random status effects.
*   **Maintenance Issue:** The ingredients are rebelling and mixing incorrectly, causing random chaotic status effects (bouncing, freezing, shrinking) across the level.
*   **Enemies:** Sentient mortar-and-pestles that try to grind you, splash-potion slimes, and angry mandrake roots.
*   **Mini-Boss: The Mandrake.** A giant root that screams, stunning both girls. Clementine must stand in front and use the **Umbrella** to block the sonic waves, while Lucretia uses the **Jackhammer** to burrow under it and attack from below.
*   **Main Boss: The Unstable Elixir.** A giant, shapeshifting potion in a massive metal cauldron. It alternates between being a heavy liquid (splashing damaging goop) and a metallic sentinel. When metallic, you must use **Magnet** (Red) to repel off it to safety. When liquid, you must use **Jackhammer** to dig trenches to drain the goop away from the arena center.
*   **Co-op Vignette:** Clementine accidentally drinks a "Love Potion" enemy projectile and gets literal heart-eyes, chasing Lucretia around a cauldron. Lucretia panics, drinks an "Invisibility Potion" to hide, but because she is blushing so hard, her bright red face floats in mid-air, completely giving her away.
