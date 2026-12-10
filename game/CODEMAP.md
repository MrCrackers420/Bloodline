# wilds map: the pieces of src/wilds, joined in filename order = wilds.html (18892 lines, 2444 KB). Sections only; line numbers are LOCAL to each piece. Find a function: grep -n "function NAME" src/wilds/*.js | cut -c1-200, then Read offset/limit.
### 00-head.html (4 KB)

### 10-style.css (43 KB)

### 20-body.html (10 KB)

### 30-items-recipes-skills.js (163 KB)
- L566 §paid pieces: walls, floors and stairs are not items. Bui
- L717 §Field craft (content update): seasons, warmth and layers
- L772 §runes: spells carved on stone. Select one and press B; e
- L780 §thirst: a second, slower meter. Water from the river ban
- L787 §classes: you ARE an animal. One per player, chosen once;
- L817 §skills: one point every two in-game days; every animal a
- L1104 §the Raccoon's washing: rinsed food is its own item, so a
- L1110 §the kitchen's refined dishes: only a Raccoon cooks them,
- L1185 §the shovel and dirt (digging, ditches, wells)
- L1199 §metallurgy and chemistry: the den's kiln and foundry mak
- L1225 §bronze and bone: tin (a pale ore found only in the Badla
### 32-world-terrain.js (193 KB)
- L1 §the Rat King's wall: a stone brick wall along the north 
- L133 §the world: grown from the seed, the same every time; wha
- L220 §A bigger desert with an oasis, and the Badlands beyond t
- L272 §The Shardling Caves and the Enchanted Forest, each grown
- L277 §the caves
- L313 §the forest
- L424 §terrain: hollows and plateaus with real heights, cliffs 
- L750 §drawing: every row of squares that has height is one ent
- L828 §the soft shadow of higher ground. Worked out for a whole
- L929 §the angled camera turned (RT): the ground with height is
- L936 §heights under the angled camera's lens (HQ). The lens (w
- L997 §the turned view's cliff faces, painted the way the strai
- L1035 §soft shadows in the turned view: the same ambient occlus
- L1103 §level ground at the rim of a hollow, in the turned view.
### 34-saves-living-world-craft.js (143 KB)
- L1 §saves
- L62 §a world in play
- L176 §the beaver dam: a project filed under the Beaver (the pl
- L189 §the wooden ship: a Beaver-filed project (planning table,
- L224 §the meadow trader: he lives in the Beaver meadow all the
- L316 §the desert trader: a wanderer who comes in through the w
- L492 §the living world: weather, grazing, breeding, hunting, s
- L626 §the herd: fear, bare meadows, mange, and a tame flock yo
- L692 §runes: casting
- L714 §wildfire: dry lightning, and sparks from open fires. It 
- L885 §Field craft: state, soil, journal, tracks
- L973 §weather by season, and the soil under your boots
- L985 §the journal
- L1074 §tracks, rare trails and buried caches
- L1114 §the pack: weight, and what it does to your legs
- L1128 §layers: insulation, wet cloth, metal
- L1145 §rot: wood left to the weather goes soft over two weeks a
### 36-rot-buildings-illness-den.js (125 KB)
- L1 §structures: wood that touches rots together. Walls, stai
- L125 §buildings: a closed space made of player-made pieces, at
- L185 §illness: a cold, scurvy, Toe Foot (which climbs into Kne
- L324 §Field craft: stations, planning table, carts, events
- L457 §carts
- L479 §the planning table
- L487 §the goal trail: what to do next, worked out from the wor
- L569 §the cabin: raised from a kit, in the dry months, on a su
- L589 §the starter mud house: a small cob house near the spawn 
- L631 §the Mole's den: a bunker under the hill, reached by a la
- L746 §the Raccoon: washing, and the chef's pot
- L857 §clothing slots
- L869 §the clock: once a second
- L921 §farm hooks: seasons, water, seed, soil
- L945 §Field craft: the book (journal, pack, wear, plans), the 
- L1033 §drawing the book
### 38-journal-icons-bag-actions.js (158 KB)
- L1 §the journal's pages: drawn by hand in pencil or quill, o
- L116 §soil sampler
- L158 §tracking stake / trail camera
- L198 §a new area
- L336 §painting the ops onto a canvas
- L605 §the season's light (the warm / wet / load bars are in th
- L614 §pieces
- L708 §icons for the new items (drawn once, in the same toon st
- L953 §day and night (Don't Starve's clock)
- L978 §the bag
- L1006 §what you do
- L1179 §Signature moves, unlocked when the Duneworm falls (wd.dw
### 40-second-action-build-partner.js (142 KB)
- L1 §the second action: where two real things can be done at 
- L157 §build mode (Terraria's: hold the piece, place it on the 
- L161 §the free camera: at a builder's bench the view lets go o
- L214 §plans: walls, floors, stairs and rooms are only drawn up
- L310 §blood: wounds spatter the ground, dry to brown and fade;
- L424 §salt against snails. Rock salt is thrown (it lands where
- L468 §hurt, death and waking
- L504 §the combat rat: tamed with meat, tied to one player, fol
- L619 §the partner: a second animal, chosen once (partner anima
- L633 §every animal has its own bag (partner animals plan): the
- L738 §partner sickness (partner animals plan, step 4): the pla
- L804 §partners wear what is in their bag: the best armour, hel
- L910 §the swap (partner animals plan): you and your partner tr
- L988 §walking over the land: hills, plateaus and holes have re
### 42-survival-mines-bosses.js (167 KB)
- L1 §SURVIVAL mode (internally still `wd.hc`, saved as `sv`; 
- L26 §the mines: a mineshaft in the woodland leads down to a m
- L39 §THE LOWER WORKS: a dungeon between the mine and the snai
- L234 §the giant snail's fight. f.st: 'sleep' (it has not woken
- L307 §the boss's hazards: it remembers where each player has b
- L397 §the Lower Works at play. A fight room starts when a play
- L447 §the Rat King: caged in the mine's farthest room. Freeing
- L510 §the Rat King's rat hole (in the stone wall north of the 
- L583 §the mine in the angled cameras (angled, over the shoulde
- L649 §hibernation (animals plan section 12, step 2): an animal
- L804 §a craft the animal carries on alone: swap in the middle 
### 44-coop-step-vampire-spoilage.js (141 KB)
- L1 §local co-op: up to four on one world and one screen, eac
- L94 §one step of the world
- L129 §walk-through doorways: the cave mound, the mineshaft, th
- L231 §the Vampire General (Sanguine Forest, slice 1). A vampir
- L240 §spoilage: every food and ingredient has a shelf life in 
- L277 §the keychain: every key clips onto it and stays there. T
- L286 §the Rat King copies keys. He is the only one who can: a 
- L742 §the Duneworm (Badlands, slice 1). It sleeps under a sand
- L854 §after a boss falls: its small kin fill its ground (and d
### 45-gore-items-3d.js (11 KB)
- L1 §3D gore and dropped items (Settings > Display > 3D model
### 46-pictures.js (171 KB)
- L1 §pictures
- L441 §straight down (the top-down camera): the plants, bushes 
- L529 §rounded bodies from above: each oval of an animal (body,
- L690 §creatures standing up (the eye camera, seen from low dow
- L858 §built pieces seen from the side or from behind (the eye 
### 47-animal-pictures.js (38 KB)
- L1 §the player is a monkey: it walks on all fours, its gait 
- L52 §each animal looks like itself (animals plan 2a): the mon
### 48-den-forest-ground-3d.js (195 KB)
- L1 §the Mole's den, below ground: a bank of earth full of fo
- L312 §the Enchanted Forest
- L427 §rats: wild ones, and each player's own with its gear on
- L499 §the third dimension. Everything that stands leans away f
- L571 §built pieces, drawn with height: a wall is a box LH tall
- L590 §the angled camera turned: built boxes. Each face that lo
- L697 §first person: furniture, stations and built pieces as sm
- L1418 §HDR lighting (Settings > Display). A post-pass over each
### 49-ground-lens.js (68 KB)
- L1 §the surface ground: flat, never changes, so it is painte
- L406 §sprites: things that never change shape (trees, rocks, b
- L414 §the compass: a dial at the top of the view of any player
- L455 §the eye camera: a real pinhole lens standing at a spot i
### 49a-eye-camera.js (141 KB)
- L38 §the eye camera's sky: the sun and the moon on their way 
- L126 §the angled camera's perspective: the view is painted int
### 49b-gl-renderer.js (39 KB)
- L1 §the GPU renderer (WebGL 2). First person and over the sh
- L75 §colours: every CSS colour the pictures use, as [r, g, b,
- L83 §growable vertex lists
- L90 §the primitive bridge: one m3Kit part as triangles (each 
- L107 §the ground in the depth buffer: 16 x 16 squares to a chu
- L122 §the billboard atlas: the pictures of this view, painted 
- L127 §the camera seam. Every GPU view is a view matrix V, a pr
- L134 §one eye view through the GPU. EY: eyeCam's camera; items
### 50-hud-bag-craft-menus.js (180 KB)
- L1 §the HUD
- L75 §menus in the world (first person). The bag panel (the ba
- L251 §the bag panel
- L258 §the bundle, as in Minecraft: a pouch holding a mix of it
- L308 §the stack you pick up is drawn in your hand: it follows 
- L640 §the craft menu's views: group by station or by type, fil
- L693 §how many? (Palworld's way): pressing a recipe that can b
- L739 §the animal select: a live portrait of the animal you are
- L875 §Raccoon and den tests
- L913 §pause, menu, leaving
- L984 §game snapshot: one JSON file that puts the game back at 
### 52-input-sound.js (177 KB)
- L1 §input
- L95 §touch: a floating stick anywhere on the world, Attack / 
- L192 §the loop
- L233 §sound: a calm day, a cold night, a heartbeat in the dark
- L291 §junk instruments: a band that falls in on one beat, and 
- L614 §the area tracks. Every area that is not the open woodlan
- L789 §the world's own voice: rain, wind, water, fire, birds, f
- L843 §spatial sound: every sound in the world is heard from Pl
- L858 §footsteps, by what is underfoot
- L859 §footprints in mud: soft ground (the wet shore of a pond 
- L883 §the shovel stroke (shovelBeat does the sound and the ear
- L916 §what the hands do
- L961 §creatures
- L1017 §the sky and the ground
- L1076 §the continuous beds (rain, wind, water, fire, cave, glad
- L1166 §controller and Back on this page (the Catacombs's menu c
### 53-adventure-packs.js (77 KB)

### 54-adventure-bridge.js (18 KB)

### 55-bonehands-boss.js (17 KB)

### 57-chime-vault.js (12 KB)

### 90-tail.html (0 KB)



### 2026-11-09 Resonance compatibility port
`src/wilds/58-occult-ecology-network.js`: new wildlife, occult items and recipes, new crafting machines, resonance relay and supporting save hooks. Indexed November 6 HTML used as reference; raw ZIP unavailable, so partial compatibility port, not full exact source merge. See `MERGE-RESonance-Network-2026-11-09.md`.
