# spl-sandbox
3D car audio simulator. Build a sub, box and electrical system, then hear it play your music. Runs in your browser.

https://spl-sandbox.pages.dev

# Features

## Cone and suspension physics
Your song is run through the simulation, and the cone moves by the travel it calculates.
- **Surround dimpling:** the surround buckles into flat sides and creases as the cone pulls in. Which subs do it, and when, is calculated from the shape of the surround.
  <img width="1500" height="680" alt="1-dimpling" src="https://github.com/user-attachments/assets/e1a855d2-eaee-4684-83bf-0b457e72a6c6" />
- **Bottoming out:** the cone stops at its limit, and you hear the knock
- **Coil heating:** the coil warms up through the song, its resistance climbs, and output drops
- **Unloading:** cone travel climbs below the box's tuning, like a real ported box
- **Multiple subs:** cones push back on each other through the air they share
- Slow motion, 3x and 10x motion, cutaway and exploded views

## Full electrical system
The amp only makes the power your electrical system can feed it.
- **219 real monoblock amps** from 28 brands, 157 modeled in detail
  <img width="2608" height="1997" alt="4-amplifiers" src="https://github.com/user-attachments/assets/4885a0cd-57a3-4e84-a7ed-f866bd2497cc" />
- **Batteries:** AGM and lithium, up to large lithium banks
- **Alternators:** stock size up to 400 A, and you can run several
- **Voltage drop** that follows the music, and headlights that dim with it
- **Clipping,** with an explanation of what is holding the amp back
- **Gain control** with a "Set it for me" button for the loudest clean level
  <img width="1524" height="520" alt="2-gain-control" src="https://github.com/user-attachments/assets/35ddc622-1392-4478-8f75-af6d06532036" />

## 3D wire routing
Power, ground and speaker wires are routed through the vehicle and drawn in 3D.
- Runs from the battery and alternator to the amp, then to each sub's terminals
- Finds its way around the box, subs and bracing
- Cable ties, grommets, fuses and distribution blocks
- Power wire up to 4/0 gauge, with multiple runs
<img width="2000" height="1286" alt="3-wire-routing" src="https://github.com/user-attachments/assets/8927dc3f-22b4-456a-ab25-6a431a7afa16" />

## Subwoofers
- **353 real subs,** using published Thiele/Small specs
- <img width="1840" height="490" alt="5-subwoofers" src="https://github.com/user-attachments/assets/632b3fb8-f535-4309-a8f7-cd1f12b6503c" />
- **224 modeled in detail** from photos, including baskets, motors, terminals and vents
- Up to 200 subs in one build, with series and parallel wiring
<img width="2720" height="5322" alt="all-subwoofers" src="https://github.com/user-attachments/assets/001a920d-6d87-4498-b640-284e9141512f" />

## Enclosures
- Sealed, ported, 4th and 6th order bandpass, and transmission line
- Round, square and slot ports, with end corrections
- **Wall flex:** panels bend from the pressure inside, based on wood thickness and bracing
- **Stuffing** for transmission lines
- **Fits the car:** oversized boxes shape themselves to the inside of the vehicle
- Paint, wraps and port fur that moves with the air
<img width="1063" height="387" alt="6-box-fits-car" src="https://github.com/user-attachments/assets/f8342d8e-aa85-4be0-907e-f34b88657a47" />
<img width="1063" height="437" alt="6-enclosures-exploded" src="https://github.com/user-attachments/assets/d7d26459-c8e3-41e9-8a85-35d08521c5f1" />

## Vehicles
- Five vehicle types with full interiors, or a room
- Opening doors and trunk, and removable seats
- Panels, mirrors and the whole car shake with the bass
<img width="1252" height="1847" alt="7-vehicles" src="https://github.com/user-attachments/assets/4d800934-abdf-426f-ab90-16db8d97221d" />
<img width="1873" height="361" alt="8-interiors" src="https://github.com/user-attachments/assets/42327170-da9e-4817-96fa-de68fe632079" />

## Music and graphs
- Play your own songs, built-in songs or test sweeps
- Graphs for SPL, impedance, cone travel, port air speed and phase
<img width="1063" height="885" alt="9-graphs" src="https://github.com/user-attachments/assets/dd378f8e-09ff-4403-bc0b-a81a07ba4c1d" />

# Known limits
- No cabin gain: the vehicle does not change the SPL
- Suspension stiffness does not change with travel
- Dimpling, coil heat, wall flex and car shake are estimates, and the app labels them

# Built with
TypeScript, React, Three.js. Physics module written with Fable 5.2, subwoofer and amp models made and refined by me and Fable 5.2.
Over 3,000 automated tests on the calculations.

Some of my little creations:

<img width="1279" height="740" alt="image" src="https://github.com/user-attachments/assets/9aa5eb46-aaff-4d79-8b78-6eb15af03f85" />
<img width="1279" height="737" alt="image" src="https://github.com/user-attachments/assets/a62a63df-5d3e-4e2d-aa1a-993b0f7f89e2" />
<img width="1277" height="742" alt="image" src="https://github.com/user-attachments/assets/13a740b1-7daf-4b91-a5ca-cdd7f7eca339" />
<img width="1280" height="743" alt="image" src="https://github.com/user-attachments/assets/ba5536c7-fbc2-4b90-b26c-f9eb4d5b770c" />

© 2026 Impact Pulse LLC. All rights reserved.
Not affiliated with any brand listed.
