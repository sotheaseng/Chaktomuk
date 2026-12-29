# Chaktomuk

An open-world driving game set in Phnom Penh, Cambodia. Drive real streets, get out and walk, take taxi fares, race, or just cruise the riverside.

**This is a test version, so expect bugs.** Windows only.

### [⬇ Download Chaktomuk.exe](https://github.com/sotheaseng/Chaktomuk/releases/latest/download/Chaktomuk.exe)

![The Royal Palace seen from the riverside](pictures/palace.jpg)

## How to get it running
You need Windows 10 or 11 (64-bit). It is one portable file: nothing to install, and it plays offline.

1. Download `Chaktomuk.exe` with the link above. You will also find it under **Releases** on this page.
2. Put it in a new folder of its own, on a drive with at least 5 GB free.
3. Close browsers and other games. The city uses a lot of memory.
4. Double-click `Chaktomuk.exe`. It unpacks itself and then builds the whole city, so the menu can take two minutes or more to show.
5. Start the game. Press **Esc** at any time for settings and the full list of controls.

To remove it, delete the folder.

### If something goes wrong
| What you see | What to do |
|---|---|
| "Windows protected your PC" | The game isn't signed by a registered publisher, so Windows warns about it. If you trust this page, choose **More info**, then **Run anyway**. |
| The browser holds back the download | It is a new file that few people have downloaded. If you trust this page, choose **Keep**. |
| Nothing happens after double-clicking | Wait a minute, because it is unpacking. If there is still no window, check that drive C: has at least 2 GB free. |
| It runs slowly | Press **Esc** and lower **Graphics**, which takes effect the next time you start the game. You can also set **Anti-aliasing** to FXAA or Off, which works straight away. The game never lowers its resolution by itself. On a laptop, plug in the charger. |
| It closes by itself or the screen goes white | It has probably run out of memory. Close other apps, lower the graphics quality and start it again. |
| Your car is stuck | Press **G**. |

It has been played on a PC with 16 GB of RAM and an RTX 2060 (6 GB). Weaker PCs may struggle.

## Controls
| Key | What it does |
|---|---|
| W A S D | Drive or walk |
| Mouse | Look around |
| Space | Handbrake, or jump on foot |
| Shift | Run |
| F | Get in or out |
| E | Start a job, order at a shop counter, open the garage |
| P | Spawn any vehicle, set the time and weather |
| M | City map and route |
| J | Jobs and races |
| T | Take taxi fares |
| Q | Punch on foot. In a vehicle, hold for the radio wheel |
| R | Next radio station |
| H | Horn |
| C / V | Change camera / look behind |
| G | Reset a stuck vehicle |
| N / B | Skip one hour / start or stop rain |
| Esc | Pause and settings |

To hear your own songs on the radio, put them in the `Music` folder that appears next to the game.

## The National Olympic Stadium
The stadium stands at its real place, rebuilt from map outlines, satellite pictures and photos. You can walk all of it: the painted stands, the rim, the grandstand, the indoor hall, the promenade and the pools.

- **Run a timed lap:** stand on the finish line, in front of the grandstand, and press **E**. The game saves your best 400 metres.
- **Kick the ball:** walk up to it and press **E**. A match is played every day from 15:30 to 19:45, and you can join in. The score is on the big screen.
- **Swim:** walk into either pool, or jump off the diving tower.
- **Best times to visit:** early morning and from about 17:00, when the joggers and the dance aerobics classes are out. After dark the floodlights come on.

![The Olympic Stadium in the afternoon](pictures/olympic-stadium.jpg)

![The Olympic Stadium under floodlights](pictures/olympic-stadium-night.jpg)

![The Olympic swimming pool](pictures/olympic-pool.jpg)

## Version history
The download link at the top always gives you the newest version. To update, replace your old `Chaktomuk.exe` with the new one and keep it in the same folder, so your `Music` folder still works.

### v0.3 (29 December 2026)
**Streets**
- Every road in the city was checked for walls and buildings standing in the way. Roads with something in them went from 168 to 46, and most of what is left only touches the kerb
- Lanes no longer run through buildings, and houses no longer stand over the kerb
- Lane paint follows Street View on the streets that were checked. Many mid-size streets have no paint in real life, so the painted lanes there are gone
- Many small lanes are now concrete or dirt instead of asphalt

**Temples and yards**
- Each temple has one golden prayer hall, with plain houses for the monks, tiled yards and shade trees
- Bare brown yards around houses are paved
- Better roof colours and sugar palms

### v0.2 (29 December 2026)
- The National Olympic Stadium, rebuilt at its real place: timed laps, a football match you can join, both pools, joggers and aerobics, and working floodlights
- Anti-aliasing setting in the Esc menu
- The picture always stays at full resolution, and it is sharper
- Fewer stutters while driving
- Better building heights, roofs and gardens

### v0.1 (29 December 2026)
- The first public test version: central Phnom Penh on real map data, with its landmarks, markets and riverside
- Driving, walking, taxi fares, jobs and races, the radio wheel and the vehicle spawn menu

## Report a problem
Open **Issues**, then **New issue**, and say where you were and what happened. A screenshot helps. If the game crashed, attach `Chaktomuk-log.txt`, which the game writes in its own folder.

## Pictures
All taken in the game.

![Stung Meanchey flyover](pictures/flyover.jpg)
*Stung Meanchey flyover*

![Independence Monument](pictures/monument.jpg)
*Independence Monument*

![Wat Phnom](pictures/wat-phnom.jpg)
*Wat Phnom*

![Central Market](pictures/central-market.jpg)
*Central Market*

![The riverside in the evening](pictures/riverside.jpg)
*The riverside*

![Koh Norea Bridge](pictures/koh-norea-bridge.jpg)
*Koh Norea Bridge*

![Connexion on Koh Pich](pictures/connexion.jpg)
*Connexion, Koh Pich*

![Koh Pich arch](pictures/koh-pich-arch.jpg)
*Koh Pich arch*

![Norodom Boulevard on a rainy night](pictures/norodom-rain.jpg)
*Norodom Boulevard in the rain*

## Terms
This game is not open source. You are welcome to download it and play it for free to help test it. Please don't re-upload it, sell it or take it apart. All rights reserved, except for the map data, models and software credited below, which keep their own licences.

## Credits
- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL
- Building outlines: [Microsoft Global ML Building Footprints](https://github.com/microsoft/GlobalMLBuildingFootprints), ODbL
- Vehicle models, changed for the game, all [CC Attribution](https://creativecommons.org/licenses/by/4.0/):
  - [2015 Hyundai Tucson](https://sketchfab.com/3d-models/7674a3bd168a451daf73fc0a33d39589) by razor24
  - [2015 Audi Q7](https://sketchfab.com/3d-models/65917c52e0b24f1289126128600ed7aa) by razor24
  - [2011 Dacia (Renault) Duster](https://sketchfab.com/3d-models/30bc2e09de66426bb67be72c95fa2476) by razor24
  - [2014 Fiat Ducato](https://sketchfab.com/3d-models/8a651ad182414bb0a8b6c6d8d5bd7c01) by razor24
  - [Nissan Altima](https://sketchfab.com/3d-models/b0e2cab3e44b4784bb89489d4782954f) by SalDev73
  - [Mazda 3](https://sketchfab.com/3d-models/8655b41265824913b45612cdd85090aa) by dakshrajput2020
  - [Mazda CX-5](https://sketchfab.com/3d-models/0ca0354c7b2a41bbb84c835ff046e8e5) by tnnv
  - [Kia Sportage (SL 2011-2014)](https://sketchfab.com/3d-models/f15205a444fb42f7a2ebf6765a36026a) by farhad.Guli
  - [Tesla M3 model](https://sketchfab.com/3d-models/3a602469d7874d1397efa67182198705) by wintrez
  - [Lexus RX300](https://sketchfab.com/3d-models/6f2f754c78794734b794237913ba97cc) by David_Holiday
  - [Ford Ranger 2002](https://sketchfab.com/3d-models/63515c5e20914d6496d1470ddc366a78) by David_Holiday
  - [Vino](https://sketchfab.com/3d-models/2205f4e69bc64df3aab03c71ab9d7492) by minghau
- Made with [three.js](https://threejs.org) and [Electron](https://www.electronjs.org)

Characters, shops and brands are invented. Not affiliated with any real business shown on the map.
