![A silver-blue open sports car being put together, its tyres and wheel rims still in the air](docs/media/parts-in-the-air.jpg)

# Miss Daisy

Miss Daisy is a Rust system for vehicles in games: how they drive, how they ride, how they are built from their real parts, and how those parts bend, tear and come off in a crash.

> **Where the code is today.** This repository will be its home, but the code has not moved here yet. It lives in [Foreplay](https://github.com/xirtus/Foreplay), our game engine: the vehicles and their crashes in [`crates/foreplay-crumple`](https://github.com/xirtus/Foreplay/tree/master/crates/foreplay-crumple), the driving in [`crates/foreplay-gameplay/src/vehicle`](https://github.com/xirtus/Foreplay/tree/master/crates/foreplay-gameplay/src/vehicle).

## What it does

### Tyres that heat, wear and burst

Grip depends on the tread's temperature, the pressure inside and how much rubber is left. A burnout smokes, a locked wheel grinds a flat spot that you then feel at every turn, and a tyre worn through to its cords bursts. On standing water the car can float off the road.

![Island road after a pile-up: a teal saloon has lost a front wheel and its nose, and the screen lists the load and grip of each tyre](docs/media/island-pile-up.jpg)

Measured on flat, dry asphalt with the bench below:

| | Apex GT | Vanguard V8 |
| --- | --- | --- |
| 0 to 100 km/h | 4.38 s | 5.96 s |
| 100 to 0 km/h, anti-lock brakes | 32.9 m | 37.2 m |
| 100 to 0 km/h, wheels locked | 38.2 m | 43.0 m |
| Most cornering | 1.15 g | 1.02 g |

### Suspension, ordinary and active

Every wheel has its own spring and damper and follows the ground under it. Active suspension holds the body level instead. Here the same car crosses the same bumps twice with 55 loose glasses on its hood: with active suspension it leans 0.13 degrees and all of them stay up, on ordinary springs it leans 3 degrees and 54 fall. The glasses are simulated, not animated. The code is in [`level.rs`](https://github.com/xirtus/Foreplay/blob/master/crates/foreplay-gameplay/src/vehicle/level.rs).

![Two views of one car crossing speed bumps: the tower of glasses stands with active suspension and falls on ordinary springs](docs/media/level-ride.webp)

### Crashes worked out from the metal

No dented version of any car is drawn beforehand. Panels, beams and frames have a thickness and a strength. In a crash they fold where they are weak, tear where they are pulled too far, and bolts, clips and welds let go one by one. There is a detailed solver for films and a light one for playing. The light one works out a whole wall crash in about 50 ms on a four-core machine.

![The sports car folding its nose against a wall](docs/media/wall-crash.webp)

### Cars that come apart into real parts

A car is a list of parts as a workshop would order them: rails, doors, glass, seats, radiator, brakes. The four-door saloon has 377 of them, held by 2,819 bolts, clips and welds. You can take any car apart piece by piece and put it back, and the parts book gives each part's number, its weight, what holds it and the tool for it.

![About 170 parts lying on the ground fly together into a finished car](docs/media/parts-to-car.webp)

### Cabins

The inside is built the same way: seats with sewn cushions, a dashboard with lit dials, vents, switches, lids and a steering wheel, all separate parts that can break loose too.

![The driver's view inside the saloon: beige seats, dials, vents, radio and gear lever](docs/media/saloon-cabin.jpg)

### From bicycles to fire engines

There are 50 base cars, buses and trucks (with 19 second closer drawings and variants, including `Madras-v2`, `Batik-v2`, `Chiffon-v2` and `Lame-v2`) and 21 two-wheelers so far, all named after fabrics. The two-wheelers lean, wheelie, hop and fall over, and they can be picked up again. [The full list](https://github.com/xirtus/Foreplay/tree/master/crates/foreplay-crumple#readme) says what each one is.

![Four motorcycles: a red sports machine, a long-forked chopper, a teal cruiser and a dirt bike](docs/media/four-bikes.jpg)

### Crashes you feel, traffic, windscreens and small dents

Recent additions landed in [Foreplay](https://github.com/xirtus/Foreplay) extend the live crash loop beyond big crumple folds:

- **Felt impacts and dangling panels (`#414`):** `Vehicle::lurch` moves the driver's head, back and chase camera on hard stops and hits (with sparks, dust, grit and a brief slow-motion hold via `Garage::hold`). `Wreck::unzip` (`foreplay-crumple/src/live/dangle.rs`) leaves outer panels that lost half their joints hanging from remaining bolts or hinges, dragging with sparks until they drop off.
- **Traffic with real cars and distracted drivers (`#418`):** `foreplay-showcase/src/play/traffic.rs` puts Eris's drivers (`Driver::of`) into part-built cars with their own haste, following distance and attention lapses. After a hit, drivers are dazed or out cold, stop, come round and drive on in what is left of the car.
- **At the wheel and airbags (`#443`):** `Cockpit` reads rim thickness and hand positions from each car's drawing (`held_at`, `on_rim`), the wheel turns with `Vehicle::helm`, airbags fire past a 20 km/h forward impact (`Vehicle::airbags`, `play/drive/airbag.rs`), and `live/cowl.rs` keeps the hood out of the cabin while riding up the windscreen.
- **Laminated windscreens (`#450`):** `live/crack.rs` keeps up to five spiderweb cracks per pane (from 6 mm frame bends, hood impacts and bullet holes) and holds the glass in its frame until the frame lets go.
- **Small dents and solid cars (`#452`):** `live/dent.rs` and `Vehicle::struck` dent sheet metal below crash-node size from kicks, punches, swung blades, bullets and parking bumps (cumulative hits, bumper and door forgiveness thresholds, plastic recovery, side windows shattering above 45 J), and cars are solid to people on foot.
- **On the island (`#442`, `#453`):** `foreplay-tessera-scatter/examples/isla` puts a drivable car beside a breakable house (`foreplay_hometown::block`) and spawns up to 28 nearby `foreplay-crumple` cars running on Eris's errands alongside 72 people.

## Try it

You need Rust. Everything runs from Foreplay for now:

```sh
git clone https://github.com/xirtus/Foreplay
cd Foreplay
```

Acceleration, braking and cornering, the numbers in the table above:

```sh
cargo run --release -p foreplay-gameplay --example tyre_bench -- numbers
```

Drifts, spins, wet roads, a curb and a muddy hill, one row for each run:

```sh
cargo run --release -p foreplay-gameplay --example mrsdaisy -- handling-compare
```

The parts book of the saloon, in the order it comes apart:

```sh
cargo run --release -p foreplay-crumple --features render --bin crumple -- book --car poplin
```

Drive the saloon into a wall and get a picture of it. `sky.hdr` is any panoramic HDR photo of a sky, and it lights the scene:

```sh
cargo run --release -p foreplay-crumple --features render --bin crumple -- live sky.hdr wreck.png --car poplin
```

![What that command draws: the saloon with its nose crushed, the hood standing up and a front door hanging open](docs/media/saloon-wreck.jpg)

To add a vehicle of your own, read [Making a car](https://github.com/xirtus/Foreplay/blob/master/crates/foreplay-crumple/MAKING_A_CAR.md).

## What is not done yet

- The code has not moved into this repository, so it cannot be used without Foreplay yet.
- Each car's weight, balance and inertia do not yet come from its own parts.
- Two crash tests just miss their limits: engine damage in the 35 mph wall crash, and the momentum kept when one car hits another in the side.
- Many cabins are simpler than the one shown here.
- Lamps do not switch on yet, and their ribbed glass shows only in the still pictures and films, not in the game.
- Background traffic cars on the island do not have visible drivers yet.
- You cannot take parts off by hand in the game yet, only from code.

## The whole stack

Each of these does one thing well. They were made to work together, and they meet in Foreplay.

| | What it makes | |
| --- | --- | --- |
| **[Foreplay](https://github.com/xirtus/Foreplay)** | The game engine where all of these meet | **Start here** for a whole game |
| **[Genny](https://github.com/xirtus/genny)** | People, from bones to skin | The people in your world |
| **[Fauna](https://github.com/xirtus/fauna)** | Animals, from bones to fur and feathers | The animals around them |
| **[Uvea](https://github.com/xirtus/uvea)** | Eyes for people and animals, grown and lit by real optics | Looks back at you |
| **[Flora](https://github.com/xirtus/flora)** | Trees, plants and forests | Where both can hide |
| **[Instinct](https://github.com/xirtus/instinct)** | How bodies move: walking, swimming, flying, faces | Moves people and animals |
| **[Eris](https://github.com/xirtus/eris)** | What people and animals want, and what they decide to do | Makes a lion hunt |
| **[MapSynth](https://github.com/xirtus/mapsynth)** | Materials grown from math, no photo textures | Bark, soil, rock |
| **[Tessera](https://github.com/xirtus/Tessera)** | A million small things, each at the detail you can see | Moss, leaves, stones |
| **[Iguazu](https://github.com/xirtus/iguazu)** | Particles that touch the world and stay where they land | Dust, spray, sparks |
| **[Neptune](https://github.com/xirtus/neptune)** | Water: oceans, rivers and waterfalls | Something to swim in |
| **[RockForge](https://github.com/xirtus/rockforge)** | Rocks that split, weather and crack | Something to climb |
| **[Miss Daisy](https://github.com/xirtus/missdaisy)** | Cars, suspension and driving | You are here |

If you want a car, you are in the right place. If you want roads, a city and somebody at the wheel, start with [Foreplay](https://github.com/xirtus/Foreplay).

## Licence and names

The code is under the [Mozilla Public License 2.0](LICENSE). You can ship a closed game with it; changes to its own files stay open.

Every vehicle is our own model, written as Rust code. There are no downloaded models, makers' names, badges or logos in it.
