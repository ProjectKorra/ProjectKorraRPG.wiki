### Full Moon [FullMoon.yml]
```yaml
name: FullMoon
description: When the full moon rises overhead waterbending is greatly enhanced due
  to its lunar affinity. This is almost always to the point where a single waterbender
  can overpower multiple opponents with relative ease.
aliases:
- fm
- fullm
- fmoon
- moon
element: Water
time: NIGHT
modifier: 3.0
attributes:
- Damage::MULTIPLICATION
- Height::MULTIPLICATION
- Range::MULTIPLICATION
- Width::MULTIPLICATION
- Knockback::MULTIPLICATION
- ChargeTime::DIVISION
- Cooldown::DIVISION
- Speed::MULTIPLICATION
frequency: 8
startmessage: A full moon is rising, empowering waterbending like never before.
endmessage: The full moon has passed, waterbending is no longer empowered!
darkensky: false
createfog: false
```

### Lunar Eclipse [LunarEclipse.yml]
```yaml
name: LunarEclipse
description: As the moon darkens during a lunar eclipse, all waterbending subsides.
  Waterbenders typically draw their power from the moon and are unable to do so while
  their connection is temporarily severed.
aliases:
- le
- lunare
- leclipse
- lunar
element: Water
time: NIGHT
modifier: 0.0
attributes: []
frequency: 22
startmessage: A lunar eclipse is out! Waterbenders are temporarily powerless.
endmessage: The lunar eclipse has ended!
darkensky: false
createfog: false
```

### Solar Eclipse [SolarEclipse.yml]
```yaml
name: SolarEclipse
description: As the sky darkens during a solar eclipse, all firebending subsides.
  Firebenders typically draw their power from the sun and are unable to do so while
  their connection is temporarily severed.
aliases:
- se
- solare
- seclipse
- solar
element: Fire
time: DAY
modifier: 0.0
attributes: []
frequency: 14
startmessage: A solar eclipse is out! Firebenders are temporarily powerless.
endmessage: The solar eclipse has ended!
darkensky: false
createfog: false
```

### Sozin's Comet [SozinsComet.yml]
```yaml
name: SozinsComet
description: As Sozin's Comet streaks through the upper atmosphere, firebending is
  drastically enhanced. With an extraterrestrial heat source so much closer to the
  planet than the Sun, all firebenders become capable of massive destruction.
aliases:
- sc
- sozinsc
- scomet
- comet
element: Fire
time: BOTH
modifier: 5.0
attributes:
- Damage::MULTIPLICATION
- Range::MULTIPLICATION
- Knockback::MULTIPLICATION
- ChargeTime::DIVISION
- Duration::MULTIPLICATION
- Speed::MULTIPLICATION
- Width::MULTIPLICATION
frequency: 100
startmessage: Sozin's Comet is passing overhead! Firebending is now at its most powerful.
endmessage: Sozin's comet has passed, firebending is no longer empowered!
darkensky: true
createfog: false
```