# The laws of physics the engines are asked

Maul2D and Maul3D each have golden values, which tell that a result has changed. They do not tell that one is wrong: towers fell and chains flew apart for many releases while every check was green. This page lists what both engines are asked beside that, so that a fault found in one is looked for in the other. Each engine's own code is in its `tools/`, with the tolerances and their reasons.

There are three parts. A law is asked where physics gives a number. Where it gives none, other engines are the measure. What no scene was written for is left to chance, with a new seed every night.

## What makes a check worth having

These rules come from checks that were green while something was wrong.

- **A scene that goes wrong is a miss.** A step that is refused, a body at no number, a tower that has fallen before anybody asked whether it lies still: none is left out, and none passes because a comparison with a NaN is false.
- **The event has to happen.** A bounce is asked only of a ball that landed, a shot of one that struck, a collision of bodies that met. Where the event is missing, the case is broken.
- **What is expected is worked out without the engine.** A speed, a mass or a place that is read from the engine hides the fault that is in it.
- **A tolerance has a reason that is written beside it,** from the method, the step or the contact's softness. It does not grow with the fault, and it is never "what comes out today".
- **A known miss has a line of its own,** with its number and its issue. A count or a worst value for a whole law hides new misses. A case that gets better by half fails too, so that its line cannot let it fall back.
- **A check counts once it has failed on broken code.** The last release with the fault is the best such code.

## 1. Laws

Each is asked over sizes from centimeters to tens of meters, over 30 to 240 steps a second and 1 to 8 substeps, and far from the origin, where that makes sense. All of them run on every change, in seconds.

| Law | What is asked | Two dimensions |
|---|---|---|
| `fall` | A throw against the integrator's own sum | The same |
| `slope` | A box stands below its friction angle and slides by g (sin - mu cos) above it | The same |
| `roll` | 5/7 g sin for a ball | 2/3 g sin for a disc |
| `bounce` | e squared of the height | The same |
| `pendulum` | The period with the bob's own inertia and the swing's correction, and no gain in height | The disc's inertia |
| `closed` | Momentum, angular momentum and energy of twenty bodies that nothing pulls | The same |
| `spin` | The flip about the middle axis against Euler's equations | None: a free body keeps its spin |
| `rest` | How deep a body lies under its own weight, at every size | The same |
| `heavy` | A heavy body on a light one, up to a hundred times its mass | The same |
| `tower` | Columns that have to stand for half a minute | The same |
| `still` | Columns of every height from 2 up come to rest, at every rate | The same, with boxes of 20 cm too |
| `shots` | Bodies thrown at ground of every make; a body without the bullet flag at ground that stands, a bullet at ground that can move | Add ground with one side: its corners, its open ends, and ground that turns |
| `press` | A box between two plates stays there and goes through neither | The same |
| `belt` | A body on a belt or a platform gets its speed | The same |
| `chain` | A hanging chain is as long as its links and hangs still, under loads up to a hundred links | The same |
| `motor` | Torque over inertia, the speed asked for, an arm that is held, and one that is too heavy | The same |
| `float` | A body in water lies as deep as it is dense | Where there is water |
| `origin` | A body, a cast shape or a character described from another origin does the same and gets the same answers, at ground of every make | The same |
| `turned` | A scene turned by a quarter, or seen in a mirror, ends the same, body by body | The same |

## 2. Beside other engines

Random scenes run in our engine and in others at pinned commits, each at the settings its own authors recommend. Paths are not compared, since they part in every engine. What a player sees is:

- what was built and no longer stands,
- how deep bodies lie in each other,
- how far joints open,
- energy from nowhere,
- the time until half of them rest,
- what went through the ground, and what flew off faster than anything could make it,
- whether the scene went wrong altogether.

The families are heaps, leaning columns, walls that stand or are struck, chains, bridges, shots and slopes. Being worse than one of the others is printed, being worse than all of them is a miss. An average hides the one scene that breaks, so a single one counts by itself: what went through or flew off is a miss whatever the others do. The seed is in the log, and one scene can be run again by its number.

Where another engine is right and ours is not, that is a bug with an issue. Where all of them are wrong, the issue says so.

## 3. Random worlds

Most faults that reviews found were one case of several that had been left out. So a world is drawn in which every body has

- a kind: static, kinematic or dynamic,
- a shape of every make, alone or with others, some of them sensors,
- locks on any of its axes, or none,
- a joint of any kind to one that is there already, or none,
- a state: awake, asleep or disabled,
- a density over three powers of ten, its own gravity, a bullet flag,

and in which bodies are woken, pushed, disabled, changed in kind and destroyed on the way. A few laws hold in all of them, and are asked after every step:

- Everything is at a number, and no step is refused.
- A locked axis does not move, to the bit.
- What is static, disabled or asleep stays where it is. What is kinematic goes where its speed takes it.
- A sensor pushes nobody: the world without the sensors goes the same way.
- Nothing passes what stands.
- Nothing hangs: no body stays in its place for half a second with a speed of over 1 m/s. A sweep that puts a body back where the step began, at a point where no contact takes its speed, does so for good.
- What never comes near anything flies as it does in an empty world.
- Without a motor or anything kinematic, energy does not grow, so no body rises higher than all of them together could lift it.
- The same world on several threads has the same hash.
- A world that is saved in the middle and restored has the same hash as the one that went on, after every step to the end.

## When one fails

A failure prints the seed, the scene's number and the call that runs it again. A result that got worse is a finding. It gets an issue, and its number goes up in the file only with a reason in the pull request.
