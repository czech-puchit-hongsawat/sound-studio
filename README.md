# Sound Studio

Build an engine sound for a quiet electric car, in the browser.

- Ten engine layouts from V-twin to V12, with exhaust, turbo, pops and gearbox controls
- Eight odd ones too: spaceship, speedboat, old taxi, tuk-tuk, steam train, horse, jet plane, 8-bit racer
- Goes quiet when you cruise, and can switch to a new sound at every stop, so it does not get tiring
- Braking has its own sound: downshifts and brake rub, reverse thrusters, train brakes and more
- Bonus sounds at two speeds you choose, such as a whinny and a cowboy's whip for the horse
- Every sound is generated live by code. There are no recordings.
- Share a sound as a link
- **Live drive** uses the phone's GPS for speed and its motion sensor for the kick when you accelerate

## How it works

| Part | Job |
|---|---|
| `Engine` | Simulates each cylinder firing into an exhaust pipe, inside an AudioWorklet |
| `Gearbox` | Turns road speed and throttle into rpm, gear changes and lift-off |
| `Fusion` | Combines GPS (about once a second) with the motion sensor (about 60 times a second), and learns which way is forward |

It is one file, `index.html`, with no build step. Live drive needs an HTTPS address.

## Safety and privacy

Set it up while parked. Speed and motion readings stay on the device.

Prototype. Not affiliated with Tesla.
