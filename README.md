# lwater — Real-Time 10,000-Particle Water Simulation (SPH) in LisaacΩ

**lwater** simulates **10,000 fluid particles** in real time inside a native **1280×720** Windows window using **SPH (Smoothed Particle Hydrodynamics)** with an O(N) spatial hash grid, pressure, viscosity, and zero external dependencies (**107 KB** binary).

- **Hold Left Click**: splash / push water with the cursor
- **SPACE**: reset dam break
- **ESC**: quit

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lwater\lwater.li -hyper_boost -cc_option "-march=native -ffast-math -lgdi32 -luser32" -q
.\projects\lwater\lwater.exe
```
