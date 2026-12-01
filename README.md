# Botania & Ars Nouveau Balance

A NeoForge 1.21.1 mod, made for the Create: Mint & Machine modpack. Mod ID: `botania_ars_balance`.

- Growth a Botania Agricarnation buys with mana earns no Ars Nouveau Agronomic Sourcelink Source. Otherwise 5 mana buys growth worth 20 Source, and Botania Revived's pool-to-Source link turns that into several times the mana spent. Crops still grow; natural growth still pays. `agricarnationGivesSource` turns it back on.
- The Volcanic Sourcelink waits after each fuel item, for longer the more Source it gave: by default a quarter of the time a Botania Endoflame takes to burn the same fuel (a coal every 10 s, a lava bucket every ~2 minutes). Each item is still worth the same; `volcanicSpeedVsEndoflame` sets the pace, 0 turns it off. The wait is saved with the block. Items eaten from several stacks or pedestals at once add their waits together (1.0.1).
- The Mycelial Sourcelink keeps half of each food's Source (`mycelialSourceShare`) and, after each food, waits as long as a Botania Gourmaryllis would take to make the same power from the same food (`mycelialSpeedVsGourmaryllis`; steak ~3.5 s, bread or a carrot ~2.7 s). Ars alone eats one food every 2 s from every stack and pedestal (1.1.0).
- The Vitalic Sourcelink pays nothing for a while after each payout: (6 ticks per Source paid) / `vitalicSpeedVsEndoflame`, 15 s after a death by default, so one sourcelink earns at most ~800 Source a minute however fast a mob farm runs (1.1.0).

**Settings:** `config/botania_ars_balance-common.toml`

## Reporting a problem

Open an issue at [TheSkyFell/botania-ars-balance/issues](https://github.com/TheSkyFell/botania-ars-balance/issues/new/choose). The form asks for the mod and NeoForge versions and a link to the game log (`logs/latest.log`) or crash report.

## Building

```
./gradlew build
```

The jar lands in `build/libs/`. GitHub Actions builds every push; the latest jar and build log are pushed to the `ci-output` branch and attached to each run as an artifact.

The plain-Java rules have unit tests (`./gradlew test`, also run by `build`).

Other mods' classes come from `stubs/`: compile-only stand-ins whose signatures are copied from the exact versions in the modpack. They are never packaged, and CI fails if a stub class ends up in the jar. If a mod this depends on changes its API, update the matching stub.

MIT-licensed (`LICENSE`). Moved here from [TheSkyFell/mint-machine-mods](https://github.com/TheSkyFell/mint-machine-mods), with its history.
