# OTDR Distance & Fiber Length Converter

Field conversions used with OTDR measurements — all in the browser.

🔗 **Live tool:** <https://firstfiber-technologies.github.io/otdr-distance-converter/>

Built by [FirstFiber Technologies](https://firstfibertech.com/) — OTDR & FTTH equipment manufacturer.

## What it does

### 1. IOR correction

If the OTDR was configured with a different IOR than the fiber really has, every event distance is scaled:

```
real length = displayed length × IOR(OTDR) ÷ IOR(fiber)
```

The tool shows the corrected distance, the difference in metres and the relative error.

Example: 10.000 km displayed at IOR 1.468, actual fiber 1.470 → 9.986 km.

### 2. Fiber length ↔ cable (route) length

Fiber is longer than the cable route because of slack loops, splice closures and spare fiber:

```
cable length  = fiber length ÷ (1 + slack)
fiber length  = cable length × (1 + slack)
```

Default slack allowance 5 % (typical aerial/duct projects use 3–7 %).

### 3. Time of flight ↔ distance

```
t(round trip) = 2 × L × n ÷ c      c = 299 792.458 km/s = 0.299792458 km/µs
L per µs      = c ÷ (2 × n)        ≈ 102.1 m/µs at n = 1.468
```

Useful to cross-check trace distance, pulse timing and instrument resolution.

## Typical IOR values

| Fiber / wavelength | IOR |
|---|---|
| G.652.D @ 1310 nm | ≈ 1.466 – 1.468 |
| G.652.D @ 1550 nm | ≈ 1.467 – 1.470 |
| G.657.A2 @ 1310 nm | ≈ 1.467 |

Always take the value from the fiber datasheet — a 0.002 IOR error is about 1.4 m per km.

## Privacy

Everything runs in the browser — single static HTML file, no backend, no tracking.

## Related tools

- [SOR Reader — OTDR .sor trace viewer](https://firstfiber-technologies.github.io/otdr/)
- [FTTH Link Loss Calculator](https://firstfiber-technologies.github.io/fiber-loss-calculator/)

## License

MIT — see [LICENSE](LICENSE).
