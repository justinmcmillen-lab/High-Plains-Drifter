# Dusty Gulch — A Wild West Simulator

By Justin McMillen

A 3D Wild West game that runs in your web browser: ride, shoot, drink, hunt, build and survive the night in a frontier town under Scotts Bluff and Chimney Rock, with Gering, the North Platte and Lake Minatare to the south. It is also a showcase of historical firearms, each modelled and loaded the way the real one was.

![Guns of Dusty Gulch](gun-showcase.jpg)

## Play on your own

Open `index.html` in a desktop browser (Chrome, Edge, Firefox or Safari). Anything you build is saved in that browser.

## Host it on Terminus (multiplayer)

`server.js` serves the game and puts everyone who connects into the same Territory: you see each other, hear each other's shots, talk, and build in one shared world that the server saves. It needs nothing but Node.js.

On Terminus (Debian):

```bash
sudo apt update && sudo apt install -y nodejs git
sudo git clone https://github.com/justinmcmillen-lab/High-Plains-Drifter.git /opt/dusty-gulch
cd /opt/dusty-gulch && node server.js
```

Then, from any computer or phone on your network or your Tailscale, open **http://terminus:8080** (or Terminus's Tailscale address, e.g. `http://100.x.y.z:8080`). Each player types a name on the title screen and rides in. Press Ctrl+C to stop it.

To keep it running all the time and start it after a reboot:

```bash
sudo cp /opt/dusty-gulch/dusty-gulch.service /etc/systemd/system/
sudo systemctl enable --now dusty-gulch
journalctl -u dusty-gulch -f          # watch who joins and what they say
```

To update to the newest version: `cd /opt/dusty-gulch && sudo git pull && sudo systemctl restart dusty-gulch`. Everything players have built is kept in `/var/lib/dusty-gulch/world.json` and survives updates.

`three.min.js` (the three.js 3D library, MIT licence) is included, so the game still loads if Terminus has no internet connection.

**Shared between players:** positions, horses, gunshots, chat, everything built, and the time of day (so the full moon comes for everyone at once).
**Each player's own:** zombies, animals, weather, money and guns. Shots don't hurt other players.

## Building

Press **N** (or tap the controller's touchpad) to start building. Pick a block with the mouse wheel or **1–9**: logs, planks, stone, adobe, brick, shingles, glass, a door and a lantern. Click to place, right-click to remove (R2 and L2 on the controller). Walls stop you and the zombies; you can stand and climb on blocks, and lanterns light the room at night.

## The guns

| Gun | Year | How it loads in the game |
|---|---|---|
| Colt 1851 Navy | 1851 | Powder, ball and rammer for each chamber, then a cap on each nipple |
| Colt 1860 Army | 1860 | Same cap-and-ball routine, with the "creeping" rammer |
| Remington 1858 New Army | 1858 | Swap in a pre-loaded spare cylinder |
| Colt Walker | 1847 | Cap-and-ball, with a 60-grain charge |
| Colt Single Action Army | 1873 | Open the gate, eject each empty with the rod, load one at a time |
| S&W Schofield | 1875 | Top-break: barrel tips down, the star extractor throws out all six |
| Double-barrel coach gun | c. 1870 | Break open, eject both shells, load two |
| Winchester 1873 | 1873 | Rounds into the side gate, then work the lever |
| Sharps 1863 carbine | 1863 | Lever drops the breech block, linen cartridge in |
| Bowie knife | c. 1830 | — |

Press **J** (or **R** with a full gun) to inspect the gun in your hand: it turns to show both sides, with its history.

## Controls

**Keyboard and mouse:** WASD move · mouse look · click fire · R reload · J inspect · E interact · Shift run · Space jump · G gun tricks · H holster · X left-hand weapon · T first/third person · B camp · N build · Enter talk (multiplayer) · 1–9, 0 switch weapons.

**PS5 controller:** left stick move · right stick look · R1/R2 right hand · L1/L2 left hand or sights · □ reload · △ interact · ✕ jump · R3 tricks · D-pad weapons and holster · tap the touchpad to build.

## Features

- Day and night, weather, lightning, aurora, sun dogs and a moon with real phases
- Gering, the North Platte, Lake Minatare, a rowboat and fishing
- Zombies at night; get bitten and you become one
- Horses that gallop and jump, a stagecoach and riders on the range
- The O.K. Corral gunfight, Wild Bill Hickok, Annie Oakley, Billy the Kid, Bass Reeves and more
- Camping, cooking and cartridge-rolling by the fire
- Meteorites: falling stars that land near you at night, and old ones out in the hills; sell them to the assayer in Gering
- UFOs that hum over the prairie at night and take cattle (and sometimes you); shoot one and it may drop something
- Ghosts, treasure lights, a stranger at the crossroads, a ghost steamboat on the North Platte, a weeping woman at the lake, lights in the hills, and a black coach on the Gering road at midnight
- Lizards, owls, coyotes, rattlesnakes, game to hunt, and a werewolf under the full moon

## Rodeo grounds and the Wildcat Hills

East of the ranch is a rodeo arena with three mini games: the bison rodeo (stay on 8 seconds, lean against the bucks with A/D or the left stick), the barrel race (on horseback, cloverleaf round three barrels) and the tin-can shootout. Your best times are kept in the browser; on a server the scoreboard keeps the top ten per game in world.json and announces new records to everyone.

Wild bison can be ridden too: walk up to one and press E. The Wildcat Hills pine forest is south-west of Gering.

## Music

The saloon's piano player, the professor, plays Satie and Chopin all day and all night, and the game plays every piece note by note on a synthesized piano, with no audio files. Inside the saloon you hear the music from the piano itself. From the street it comes muffled through the walls, and everywhere else in the Territory it carries on quietly as background music while you explore.

What he plays depends on the time of day:

- **By day:** Satie's three *Gymnopédies*, and Chopin's Nocturnes Op. 9 No. 2, Op. 9 No. 3 and Op. 27 No. 2, Mazurkas Op. 6 No. 1 and Op. 33 No. 1, the Waltz in B minor (Op. 69 No. 2), and the Preludes in G, F and B-flat (Op. 28 Nos. 3, 23 and 21).
- **By night:** Satie's three *Gnossiennes*, and Chopin's Preludes in E minor, C minor, A minor and F-sharp (Op. 28 Nos. 4, 20, 2 and 13) and Nocturnes Op. 9 No. 1 and Op. 72 No. 1.

At dusk he finishes his phrase and changes to the night pieces, and at dawn he goes back to the day pieces. Pieces come in shuffled order, about an hour of music altogether. Press E at the piano to ask for another tune. **M** turns the music on or off, and the game remembers your choice.

All of it is in the public domain. The notes come from [Mutopia Project](https://www.mutopiaproject.org/) editions under free licences: Gnossiennes No. 1 and 2 are written out in `index.html`, and the rest are in `music.js`, which lists every editor and licence.
