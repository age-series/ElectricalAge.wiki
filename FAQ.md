# Electrical Age FAQ

This page collects the most common questions people ask when they first
encounter Electrical Age. If you do not see your question below, hop on
Discord or open a GitHub issue (links at the bottom) and we will try to
point you in the right direction.

## Mod Versions & Scope

### Which Minecraft versions does this build target?

Only Minecraft **1.7.10** is supported for this branch of Electrical
Age. There are no plans to back-port or forward-port this codebase to
1.12 or other releases.

### What about Electrical Age 2?

[Electrical Age 2](https://github.com/age-series/ElectricalAge2) is a
separate, ground-up rewrite. It is not a direct continuation of this
project, so features, saves, and APIs will not match.

### Will AC power or three-phase systems ever be added?

No. Minecraft ticks at 20 Hz, so the cleanest wave the simulator can
show is a 10 Hz square wave. Internally we sometimes sub-step to keep
the Modified Nodal Analysis solver stable, but that does not reach the
player. Diodes only update once per tick, so anything above 5 Hz breaks
down, and even 1 Hz+ can create runaway shorts. Without higher tick
rates or proper inductive receivers, AC would be both inaccurate and
useless, so the team focuses on features that shine in the current
engine.

## Gameplay & Builds

### What fuels work in Electrical Age?

See the [accepted fuel list for the gas
turbine](https://wiki.electrical-age.net/index.php?title=Gas_turbine#Accepted_Fuels).

### Where can I see a big power network in action?

Check the [Examples](Examples.md) page for curated builds, including
full-scale generation, storage, and distribution setups you can adapt
to your world.

## Funding & Contributions

### Can I pay you to implement or port a feature? Do you accept donations?

Thanks for the enthusiasm, but we are not taking paid feature work or
monetary donations. The best way to help is to test, report bugs, and
keep documentation current.

### How can I help the project?

We always need:

- Translators for languages beyond American English.
- Wiki contributors who can document new mechanics or update older
  guides.
- Engineers (professional or hobbyist) who understand MNA, Thevenin, or
  Norton models and can review simulation changes.

## Contact & Community

### Where can I talk to the developers or other players?

Join the community Discord: <https://discord.gg/invite/EMGqwbv>

### How do I report bugs or submit code?

- **Issues:** open a ticket on GitHub —
  <https://github.com/age-series/ElectricalAge/issues>
- **Code:** fork the repo, push your branch, and submit a pull request.
  If you need help navigating the codebase, ask in Discord and we will
  try to guide you.
