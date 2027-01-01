# AstraGlass release history

## 1.6.1

- Changed: AstraGlass now gets your exact position only when you press **Get position**. To have it done by itself each time you stop in open space, choose **Fix automatically** under Settings › Display › When my position is unknown.
- Changed: 1.6.0 did this by itself from the start, so after the update it is set to **Ask me** once. Choose **Fix automatically** again if you want it; AstraGlass then keeps your choice.

## 1.6.0

- New: your exact position in open space. AstraGlass asks the game by itself each time you stop, or when you press **Get position** at the top of the Nav map. It enters one command, `/showlocation`, in the game's chat, and puts the chat and your clipboard back as they were. Choose **Fix automatically**, **Ask me** or **Do nothing** under Settings › Display.
- New: **Update position** asks again where the position is already known, also while you fly, for example when mining.
- New: a position that is out of date is yellow on the map, with its age. Near a planet or moon the map names it and says that the exact spot is not known.
- Fixed: the last short hop of a route to a Lagrange point could lose the known position.

## 1.5.1

- The About page fills the whole panel, with a larger logo and larger text.

## 1.5.0

- New: a greeting as AstraGlass opens. The glass lights up and rings, says "Welcome, pilot. Glass is live." in the voice you chose, and clears to the page. Before the game is running it says "The verse is waiting." instead, and during a jump nothing. A tap or a warning clears it at once. It can be switched off under Settings › Landing and sound.
- New: a fourth voice, **Eric** (American, male), chosen in the same place.
- Fixed: a route cancelled just before its end was listed as flown. The game's log says which it was, and AstraGlass now goes by that.
- Fixed: two targets with one name were taken for the same jump.
- Fixed: changing to another player counted the difference between their balances as earnings.

## 1.4.5

- Fixed: a jump broken off, or a route cancelled, seconds before its end was listed as flown.
- Fixed: a jump whose remaining time went back up while its distance was missing could be shown as arrived.
- Fixed: a new target could take over the progress of the one before if its distance was missing.
- Fixed: a target whose name was corrected during a jump lost its progress.
- Fixed: a jump that never gave a remaining time could stay on the map as flying after you left your seat.
- Fixed: the start and fuel of a route were lost if the game's log gave them just before the pick, and those of an earlier pick of the same place could be shown.
- Fixed: a place's name could overrule the game's own record of which place it is.
- Fixed: a remaining distance that went up and down again was counted twice in the session's quantum distance.
- Fixed: contract details could be kept after changing to another player.

## 1.4.4

- Dates, times and numbers are written in English everywhere, whatever language Windows is set to: for example Dec 30, 2026, 19:46 and 12,346 km. Names of recordings no longer depend on the calendar Windows uses.

## 1.4.3

- Fixed: when the star map gave the destination but not its list of jumps, AstraGlass stopped looking. It now looks again, and asks its second reader for the list.
- Fixed: a route cancelled during a jump stayed on the Route tab.
- Fixed: a jump already under way when AstraGlass was opened could stay on the map as flying after you left your seat.
- Fixed: a jump's progress went back to nothing if the game left out the distance for a few seconds.
- Fixed: names on a route's list that were read late were lost when AstraGlass was reopened.
- Fixed: a very short hop could be taken for the way to a distant moon.
- Fixed: a jump that ended somewhere other than the route's list said was listed under the planned name.
- Fixed: picking the same destination twice in a row could keep the start and fuel of the first pick.
- Fixed: the session counted distance while telemetry stood still, and could join two ships' jumps into one.
- Fixed: a screen that connected at the moment a setting changed could keep the old one.
- Fixed: a recording could begin on a data source that was just being left.

## 1.4.2

- Settings has an **About** tab, with the version, the check for new versions and the developer. The ship hologram has a panel of its own under Display, so every tab fits the panel without scrolling.
- Numbers are written the same way on every page, whatever language Windows is set to.
- AstraGlass keeps much less memory in use.
- Fixed: starting or stopping a recording at the moment the game link or the route changed could, rarely, freeze AstraGlass.
- Fixed: the kilometres flown in the session log counted quantum jumps at the speed from before the jump, so the total was too high.
- Fixed: one page that could not be drawn could stop the whole panel until it was reloaded.
- Fixed: Systems could show an arrival time of "1 min 60 s", and Flight a heading of 360° where the other pages show 000°.
- Fixed: the session log showed old totals for up to five seconds after it was opened.
- Fixed: a setting that could not be saved stayed on show as if it had been.
- Fixed: Settings went on showing the last state of the game link while the panel was cut off from AstraGlass.
- Fixed: the keyboard button on Actions could still say "Return to game" after the keyboard had been given back.
- Fixed: reloading the panel during a ship model's first download left the hologram without it for a minute.

## 1.4.1

- The AstraGlass logo is in the status line of every page. With several warnings showing, only its symbol stays.
- Fixed: a contract's pickup at a jump gateway was not detected. Two gateways in Pyro are built alike, so there the gateway is named once you have been seen at it.
- Fixed: the Pyro system was turned about 85 degrees from the game's own star map, so a position read from the star map was drawn in the wrong place.
- Pyro and Stanton asteroid bases, such as RMB-GRAY, are placed on the map when they are part of your route.
- Fixed: at a gateway, your known location could be replaced by "Your position".
- Fixed: the last row of a route could stay unfinished after you arrived, and an old route could stay on the map after you went through a jump point.
- Fixed: with the map closed in on a route, the star could shine through the figures below it.
- Fixed: jump points were missing from the map, and a destination could be listed twice.
- Fixed: the list of jumps could be lost when the game logged the number of jumps a moment late.
- Fixed: Emma added a sound to the end of "Out of quantum".
- New pictures and a new demonstration video in the README and the User Guide.

## 1.4.0

- A new **Route** tab on Nav lists every jump of the route you set in the star map: those flown, the one under way with its own progress and time, and those to come, with distance and fuel.
- The map draws the whole route instead of only the jump you are on, and says which one that is (Jump 2 of 3).
- A stop with no name is called **Waypoint 1**, **Waypoint 2** and so on. When it lies on the straight line between two known places, it is marked on the map in yellow, as an estimate, and the next jump starts from it.
- Names on the system map keep off the route's line where there is room.
- Fixed: the short last hop of a route showed as complete from its start. Every jump now shows its own progress.
- Fixed: the jump after an unnamed stop lost its start.
- Fixed: any fuel figure on the star map could confirm a destination. Only the route's own fuel can now.
- Fixed: with a pickup the map could not place, a contract could send you to the delivery first.
- Fixed: the session totals left out quantum jumps. They now show their distance beside the number of jumps, and kilometres flown on their own.
- Fixed: the same event could be counted twice in the session.
- Fixed: a replay did not show the route and contract seen during the flight. New recordings keep them.

## 1.3.3

- The next stop of the contract you are tracking now shows on the Nav map and the **Destination** tab: first where to pick up, then, once the cargo is collected, where to deliver.
- A jump you aim at the contract's marker, without the star map, is named when its length fits the way to that stop. It is marked **Likely**.
- A route you set yourself, or a target the drive names, always comes first.
- When a contract's place is not one the map knows, the Destination tab says **Contract destination not detected**.

## 1.3.2

- The spoken warnings have three natural voices: **Heart** (American), **Emma** (British) and **Fenrir** (American, male). They are recordings inside the app, so there is nothing to install and nothing extra to run during a flight.
- Choose one under **Settings › Landing and sound › Voice**, and press **Test** to hear it. Heart is used until you choose. Your Windows voice is still in the list.
- If a recording cannot be played, the Windows voice says the warning, and without one it beeps, as before.

## 1.3.1

- **Read routes from the star map** is now on for a new install. If you already have AstraGlass, it stays as you have it. Switch it on or off under Settings › Display.
- After a jump you break off, the Nav map marks an **Estimated position**, worked out from the distance that was left. The next jump starts from it, in yellow, instead of saying "Start not detected". The map needs to know both ends of the broken-off jump and to have followed it from its start.

## 1.3.0

- The trip on the Nav map is now followed by AstraGlass itself instead of by each open page, so every screen shows the same start, destination and progress.
- Reloading a page, or opening one on another device, in the middle of a jump keeps the jump's start and progress.
- Closing and reopening AstraGlass during a jump, or losing the connection for a moment, does too. The jump is taken up again only if the drive's arrival time shows that it is the same one.
- Fixed: the name of a jump's start could still be left out where the map is crowded.
- A route planned with a tap stays on the page where you planned it, until you jump or set another in the star map.

## 1.2.9

- A jump whose start the app has not detected now uses the bar under the Nav map too, instead of a line from a made-up spot. The destination stays marked on the map.
- Fixed: on a route flown in legs, the map shows the leg you are flying (microTech), with the place you set beside it (Route set: New Babbage), instead of drawing the line to the final destination.
- Fixed: a jump broken off far from its end no longer puts you at a place the game's log named on the way.
- Fixed: a late reading of the star map, or an old fuel figure, is no longer used when you set the same destination again.
- The game's place numbers now count only for the version of the game they were seen in, and are learned again after a game update. Places already learned are kept.

## 1.2.8

- A jump with no destination the app can find now has its own bar under the Nav map, with its start, its progress and the distance to go. The map no longer draws a line to a made-up spot.
- The Nav page now says **not detected** instead of "unknown" about a destination, start or position the app has not picked up.
- Fixed: a destination the game names but the map does not have is now shown by that name.
- Fixed: the name of your last known location no longer drops off a crowded map.

## 1.2.7

- A jump aimed without the star map is now named when it can be: by its length while you fly (marked **Likely**, in yellow), and by the place number in `Game.log` as you arrive. That place is also where your next jump starts.
- Fixed: the last short hop onto a station no longer replaces the route you flew.
- Fixed: during a jump with no name, **Destination** no longer shows your previous target.
- Fixed: flying to New Babbage shows New Babbage, not microTech.
- Fixed: your position on the star map is now read by the second reader when Windows misses it.

## 1.2.6

- A second reader (PaddleOCR, included) now goes over the picture of the star map when the text reader built into Windows misses the route. The app is about 40 MB larger for it, and needs Microsoft's Visual C++ Redistributable (x64), which most gaming PCs already have.
- Fixed: when the destination's name could not be read, the time or distance written under it could be taken as the name.
- Fixed: the place called Scuttle was never read.
- The route panel is now found by its NAVIGATE button too, when its heading cannot be read.
- `starmap.log` now notes the picture's size, how many lines each reader found, and which one named the destination.

## 1.2.5

- Fixed: a station whose code was covered on the star map (such as "HUR-L4") was named in part and drawn in the wrong place, with no details. A name saved that way is put right.
- Fixed: your position, as the star map showed it, is now where the next jump starts, instead of "Start not known".
- Fixed: during a quantum jump, speed, altitude and atmosphere no longer stay at their values from before the jump. They show as unknown, in yellow.
- Fixed: coming out of a short jump to a city a few kilometres out now counts as arriving.
- Reading the route from the star map now keeps trying for about fifteen seconds, and notes whether it saw the route panel.

## 1.2.4

- Fixed: after a short hop, **On arrival** could promise fuel you would not have for a long jump. The burn rate is now learnt only while fuel is being used, not while the drive slows down.
- Every jump now has a progress line on the Nav map, on every view. Cyan means AstraGlass can confirm it; yellow means approximate. A start or destination that is not known is shown by a hollow mark.
- Fixed: a jump with no name is no longer drawn as flying to your final destination when its length shows it is only a leg of the way. It fills only as far as its length reaches, in yellow.
- The lit part of a route line has a new glass look.
- Fixed: arriving at a stop no longer fills the line to the next one.
- Fixed: a target name the game sends part of the way through a jump no longer restarts the line from empty.
- A route now stays until you arrive, cancel it or change server, not for ten minutes. One the game says nothing more about is dropped after an hour.
- Route names are kept with the server they were learnt on, since the game's route numbers differ between servers. Names saved by earlier versions are no longer used.

## 1.2.3

- Fixed: early in a quantum jump, **On arrival** could promise far more fuel than you would have. The drive burns nothing while it speeds up or slows down, and that stretch is no longer counted as burn. The first figure now waits until 1% of the tank has burnt (sooner when the tank is nearly empty).
- On Nav, **This jump** is now **Still to use**: what the jump has yet to burn, matching the outlined blocks.
- Fixed: a fuel level the game does not send is a yellow dash on Flight and Systems, as it is on Nav.

## 1.2.2

- The route line on the Nav map now fills as a jump goes on, including jumps the game gives no name for and lines whose start is not known. It follows the game's estimated time, which runs evenly where the distance does not. On a route flown in legs it fills once for each.
- The Nav map no longer turns to the planet view by itself. It stays on System until you tap the planet button, and still zooms in when the two ends of a route are close together.
- Names at the start of a route are written clear of its line.

## 1.2.1

- Fixed: in a jump the game gives no name for, as to a Lagrange point, the Nav map and the Destination tab now show the destination of the route you set, when it is known.
- Fixed: the heading showed one frozen figure during quantum travel. It now shows a dash, and the ship hologram faces forward.
- Fixed: a route set in open space could put your last known location on the star.
- Names on the system map no longer cover station, gateway and cluster marks, and long destination names are no longer cut short.

## 1.2.0

- New under Settings › Display, off until you switch it on: **Read routes from the star map**. When you set a route, AstraGlass takes a picture of the game window, up to three if it has to, reads the destination and your position, then discards it. The route shows on the Nav map without a flight there first.
- Fixed: after a route with several legs, the map could remember the first stop's name as the destination. A name is now learned only when a route is flown to the end, and names learned before are forgotten.
- A route stays on the map between the legs of a longer one.

## 1.1.2

- Tap a place on the Nav map and choose Show route to draw the way there. It is drawn in AstraGlass only.
- A destination you pick in the star map now shows on the map, once AstraGlass has seen a jump to it on that server.
- The last jump stays on the map after you arrive.
- When the two ends of a route are close together, the map zooms in on them.
- When the start is not known, the planet view draws a dashed route from a hollow mark.
- A tap on the map picks the nearest place. Tap again for one hidden underneath.

## 1.1.1

- The ship hologram tilts further on a small pitch or roll, so it is easier to see. It still shows your input, not how the ship is sitting.
- Space dust now flows backwards when you fly backwards on your controller. Setting up by hand also asks for forward strafe.
- Setting up by hand no longer sticks on a question when a stick was off centre as it began. It says when to let go, and Skip always moves on.
- Bindings your game profile leaves out are taken from the layout you exported last.
- The question about setting up your flight controls waits until the bindings have stayed unreadable for a while, and is not asked once they have been read.

## 1.1

- The ship hologram tilts as you pitch, roll and yaw, and space dust streams past it with your speed and drifts as you strafe. The controls are taken from your game bindings, or set up by hand under More, Settings, Display. AstraGlass only reads them, and you can switch that off. Without a controller it follows your turns, climbs and speed. It shows your input, not the ship's true attitude or sideways movement, which the game does not send.
- Speed streaks rush past the ship during a quantum jump.
- Nav has a map of where you are, your destination and the progress of the jump, with a planet view and a system view. It shows your last known location, not your exact position.
- A rock calculator on Ops estimates whether your mining laser can crack a rock.
- The telemetry passphrase is read from your game profile, so you no longer need to paste it.
- AstraGlass says when a newer version is out. You can switch the check off.
- The quantum fuel gauge on Nav is new.

## 1.0

First public release.

- Context-sensitive ship, navigation, systems, character and operations panels.
- Native Star Citizen telemetry and action controls, including state-aware toggles and hold-to-confirm actions.
- Spoken and visual warnings, landing assistance, fuel and flight estimates.
- Quantum destination information using an Alpha 5.0 location catalogue.
- 3D ship holograms, character vitals, emotes, configurable cockpit pages and operations tools.
- Recording and replay, diagnostics and optional local-network companion screens.

Developed by Skullsplitter.
