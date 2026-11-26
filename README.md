# Submarines Thrice

A browser submarine game: intercept and sink a troop transport by sound. Slower and more deliberate than its predecessor: you give orders, the boat carries them out, and the sea runs at twice real speed.

Play: open `index.html`, or enable GitHub Pages for this repository (Settings → Pages → deploy from branch `main`, folder `/`).

It is a single self-contained `index.html`. It loads three.js r170 and two fonts from public CDNs, so it needs an internet connection.

## How to play

You give orders and the boat follows them.

- **A / D** order a new course, 1° a tap. Hold the key and the order starts to move slowly, then faster until you let go. The boat comes round and steadies by itself. A marker on the line between the A and D keys shows the degrees still to turn; past 90 it reads 90+ and pegs at that end.
- **R / F** order a shallower or deeper depth, 1 ft a tap, with the same accelerating hold. The boat goes there and holds.
- **B** opens the order of battle book: every hull you can meet, with its silhouette, characteristics, sonar and sighting ranges, weapons, and a sample of its screws and its ping to compare against a contact.
- **W / S** throttle. Up to Half (12 kn) your own noise costs little. Above it the water rushing over the hull drowns the sonar fast: at Full only loud, close ships get through, and at Flank you are deaf.
- **T** steps the clock between ×1, ×2 and ×6 real speed (shown top right). ×6 only holds while nothing is pressing: no enemy torpedo in the water, no warship inside 3,000 yards, nobody hunting you close; otherwise it drops back to ×2. Your own weapons running do not stop it.
- **Q** periscope at 25 ft or shallower.
- **Drag** or use the **arrow keys** to look around: drag right and the view turns right. The view stays where you leave it; **C** swings it back behind the boat. Hold the mouse through a turn and the view keeps pointing the same way while the boat turns under it. **Scroll** to zoom, **N** to mute, **H** to change the controls legend, **Esc** for the level list.
- **Click** a contact to select its solution; it takes a couple of seconds to upload (a bar shows it), then reads "solution ready". **1** loads it into a torpedo (**2** into a Harpoon, periscope depth only) with a short loading bar, then "Torpedo ready". **Space** fires. Each weapon has to be loaded again after the tube reloads. A weapon in the water keeps steering on the contact's solution as it changes, so a better fix after firing still helps; inside 600 yards of the real ship it homes by itself. Select another contact and press 1 again to load that one instead. **3** decoy, **4** noisemaker, then **Space**.

Below 100 ft you cannot see ships, only what the sonar works out. Deep, the view sits above the surface looking down through the water at your boat, so the ships on the surface are always seen from the top. Torpedoes run on your solution, so a poor one can miss.

## Periscope attack

At 25 ft or shallower, **Q** raises the periscope. Drag or use the arrow keys to train it; **Z** steps the magnification (×1, ×3, ×6), or scroll.

- **Reticle.** The crosshair carries a long hash mark every five divisions, numbered 5, 10 and 15, with a short one halfway between. While the periscope is up, the large number at the top of the screen is the periscope's bearing and is labelled so; your own heading and ordered course are in the line at the bottom.
- **M marks the ship under the crosshair** for the attack computer. Each mark records its bearing, measures its masthead against the reticle divisions to get a range, and judges its angle on the bow. One mark is a rough range; a second firms it up and gives a course; from the third the computer has a firing solution (course and speed). The marks are listed on the left. They go stale with time like any other solution.
- **Weapons** work in the same steps as elsewhere, with only the torpedo and Harpoon shown: marking selects the ship, **1** or **2** loads, then **Space**.
- **The Harpoon is laser-guided when fired with the periscope up.** It flies down the line of the crosshair, so keep the crosshair on the target until it hits. Lower the periscope or let the crosshair wander and it loses the beam and flies straight until you put it back. It hits whatever ship the beam leads it into.
- Through the periscope a ship is no longer an instant certain fix; only the naked eye from the bridge on the surface is.

**N** now mutes the sound (M is the mark key).

## Finding the range

A new contact is a bearing and nothing else: "Range unknown · Bearing only".

- **The data.** While you hold a contact, points lift off the newest (outer) edge of its trace on the sonar ring one at a time and float straight up to the surface, where the ship is, and settle there. Data only comes up while you hold the track: none while you are turning, none until a lost contact is regained. Each point dims with age and is gone in under a minute of game clock, so data you stop feeding thins out. Each point lands at a random range anywhere the ship could still be, evenly, so at first they fall the whole way down the bearing.
- **Bearing rate.** Every degree the bearing sweeps while you track it makes the extreme near and far ranges less believable. The span closes from both ends at a set rate per degree swept (it falls by a factor of e for every 18 degrees), so the harder you drive the bearing, the faster it closes. On one leg this never gets better than about a factor of two.
- **A new leg.** Turning or changing speed so that your own motion across the line of sight changes is bearing rate you drove yourself, and crossing it with the old leg separates your motion from the target's. That is where the big jumps come from: a good crossing leg can take a wide span to within 20% in a few samples. A bigger change, held longer, on a nearer or louder contact, gives more.
- **Cancelled data.** When the span closes, the points left outside it fade away, and new points land only inside what is left, so the data thickens where the ship is. The label follows: "Beyond 3,000 yd · Far end open", then "3,300 – 26,700 yd", then "5,300 – 9,400 yd · Range ±20%". Under about ±25% the game calls a range fix.
- **The ship.** As the fix firms up, grain gathers into a silhouette of the hull lying on your estimate of its course, with its wake astern. A merchant hull and a warship draw differently. Distant ships are drawn larger than life so they still read.
- **Decay.** What you have learned fades slowly while you hold the contact and faster once you lose it, and a target zig costs you part of it. A solution left alone opens out again.

Weapons steer on the middle of the span, so a shot on a wide one will usually miss.

## Listening for danger

- **Screws through the hull.** Inside about 4,000 yards a warship's propellers come through by themselves: faint and muffled at first, then louder, brighter and faster as it closes, on the side it is on. Close in, a low rumble joins them. Pointing at a trace still isolates one ship.
- **Pings.** Distant pings are soft and full of echo. Near ones are hard and dry. Just outside detection range each ping comes back off your own hull; inside it, the ping that finds you rings the hull like a bell. Each escort pings at its own pitch; the helicopter's dipping sonar is higher and thinner.

- **Depth.** Near the surface you hear the wash of the sea, and the noise of the sunlit layer masks faint contacts. There are no animal sounds in the background: you hear a whale, dolphins or shrimp only when you point at their trace. Below about 330 ft the sea goes quiet, traces are stronger and cleaner, and the faintest contacts can be heard from further off.

## Labelling contacts

Nothing on the sonar ring is a contact until you say so. When you go under, traces appear with no number and no label.

- **Listen.** Point at a trace to hear what is making it. After a moment a quiet prompt appears by the pointer: "click to label a contact".
- **Label.** Click the trace and it becomes S1, S2 and so on: the tracker takes it up, its label appears out along the bearing, and data starts rising from it. Clicking a labelled contact selects its solution for a weapon, as before.
- **Cancel.** **X**, or a right-click, cancels a contact: the one under the pointer, or the one selected. Its number, label, data and solution go, and the trace is unlabelled again. The key is shown top right, and the pointer reminds you when it is over a contact.
- A ship you have seen from the bridge or marked through the periscope is labelled for you.

## Biologics

Sea life draws traces on the ring too. Most of it is crackle: beds of snapping shrimp (a wide, steady, ragged smear) and schools of drumming fish (a patchy trace that swells and fades, sounding like irregular bursts of knocking). Now and then there is a whale, whose trace comes and goes as it calls, or dolphins, which flicker. None of them keeps a steady beat, which is what tells them from a ship's screw. Point at one and you hear the animal, clearly. The game does not tell you what it is: if you label a whale a contact, it gets a number, a label and rising data like any other, and its range never comes in. In the submarine duel the enemy boat is the only real contact, it appears only in that scenario, and it never uses active sonar: it listens, and shoots on what it hears.

## Scenarios

The title screen is the evening sea, filling the whole screen: the enemy formation for one mission stands in plain black silhouette on the horizon, coming at you bow-on with the low sun behind it and a small red mark over the ship you are sent for. The missions sit on an unseen turntable. Drag, or use the left and right arrows, to turn to the next; click the one in front or press Enter to begin (the number keys also work). The title then dissolves smoothly into the game, already under way, and the instruments fade up after it.

Each scenario names one ship to sink; the order is shown top left.

1. **Lone transport.** Just the transport.
2. **Escorted transport.** The transport with two destroyers. Sink the transport.
3. **Submarine duel.** One attack submarine and no surface ships. It starts 7,000 to 9,000 yards off.
4. **Battle group.** Three destroyers and no transport. One is the flagship, picked afresh each time and named by its machinery (turbine, geared diesel or twin screw). Sink that one.
5. **Full convoy.** Transport, two destroyers and a Helix helicopter. Sink the transport.

Contacts are numbered S1, S2, S3 in the order you find them and do not say what they are. Point at a trace to hear its screws, open the order of battle book (**B**, or the button top left) and play the samples to tell which hull it is. Sinking another ship does not end the scenario.

The formation starts 14,000 to 16,000 yards away, with escorts 2,600 to 4,000 yards from its centre. Enemy sonar finds you inside about 800 yards. Depth charges are set for 100 ft or less. Lightweight torpedoes search shallow but follow you down once locked.

## Tutorial

The sixth card on the mission table (marked **T**, one step left of the first mission) is a guided run. Two unarmed hulks steam slowly nearby and never react. A prompt at the bottom of the screen walks through looking and zooming (hold **Z** in, **Left Shift** out), speed, course, depth, the clock, listening, labelling and cancelling a contact, the book, closing the range band, a torpedo attack, countermeasures, and a periscope attack with a Harpoon. Each step moves on when you have done it; **Enter** skips a step.

## After action report

When a mission ends, won or lost, it is replayed in a clear 3D view of what really happened: no sonar, no solutions, only the vessels themselves.

- Every vessel leaves its true track behind it as the replay runs: you in white, the target in red, other ships in blue, your weapons in orange, enemy torpedoes in bright red. A white flash marks each hit.
- The surface is a faint translucent sheet with a grid. Ships ride on it; a submarine's track runs beneath it, with a curtain of fine lines hung from the surface to show its depth (depth is exaggerated so a dive shows at this scale).
- Drag to turn the view, scroll to zoom. **Pause / Play**, or the Space bar, stops and starts the replay, and the slider scrubs through it. The clock shows time at sea.
- **Mission select** (or Esc or Enter) returns to the title, on the next mission if you won.

## Status

Playable; difficulty is untuned for the new pace and ranges. The range estimate is a stand-in rather than a real bearings-only solver. Reworked from https://github.com/okybloc/Submarines_Twice, itself reworked from https://github.com/okybloc/Submarines_Once.
