# Magnetic Compass & Field Sources

An interactive simulation of a magnetic compass needle deflected by Earth's horizontal field and user-placed current-carrying sources. Built for high-school physics.

## How to Open

Open `index.html` in any modern browser. No server, no installation.

---

## Physics Covered

| Formula | Source | Notes |
|---|---|---|
| `B_needle = Σ B_i` | Superposition | Needle aligns with total B vector |
| `B_wire = µ₀I / 2πr` | Long straight wire | Field circles around the wire |
| `B_loop = µ₀NIR² / 2(R²+d²)^(3/2)` | Circular N-loop | On-axis field at distance d |
| `B_sol ≈ µ₀nI/2 · R²/(R²+d²)` | Solenoid end | Approximate on-axis external field |

**Constants:** µ₀ = 4π × 10⁻⁷ T·m/A &nbsp;|&nbsp; B_earth_default = 20 µT horizontal

---

## Compass Needle Behaviour

The needle always points in the direction of the **vector sum** of all magnetic field contributions at the compass centre:

```
B_total = B_earth + Σ B_wire,i + Σ B_loop,i + Σ B_solenoid,i
needle angle = atan2(B_east, B_north)
```

The red half of the needle points toward **magnetic north** (direction of B_total).

---

## Canvas Interactions

| Action | Effect |
|---|---|
| Left-click (in place mode) | Drop a source at cursor position |
| Left-click on source | Select it (yellow highlight) |
| Right-click on source | Delete it |
| Drag source | Reposition; needle updates live |

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `R` | Remove all sources |
| `Escape` | Cancel placement / deselect |
| `Delete` / `Backspace` | Remove selected source |

---

## Panel Controls

### Earth's Field

| Slider | Range | Effect |
|---|---|---|
| Magnitude | 0 – 60 µT | Earth's horizontal field strength (default 20 µT) |
| Direction | ±180° | Angle from North — simulate different hemispheres or tilted setups |

### Source Types

#### ⊙ Long Straight Wire (perpendicular to page)
- Current I (0.1 – 50 A)
- **⊙ Out of page** / **⊗ Into page** direction selector
- Field wraps in circles around the wire; direction by right-hand rule
- Place the wire near the compass to see maximum deflection

#### ◎ Circular N-loop
- Current I, turns N (1 – 200), radius R (1 – 30 cm)
- **→ Toward compass** / **← Away** sets which pole faces the compass
- Loop is vertical; its axis points from the loop toward the compass
- On-axis field strongest near the loop centre

#### ▭ Solenoid
- Current I, total turns N (10 – 2000), radius R (0.5 – 15 cm), length L (2 – 60 cm)
- **n = N/L** is the turns-per-metre density
- Points one open end toward the compass
- **→ Toward** / **← Away** sets north/south pole facing compass

### Display

| Toggle | Effect |
|---|---|
| Show B contribution arrows | Small arrows at compass showing each source's B vector |
| Show Earth B arrow | Green arrow showing Earth's field direction |
| Show field grid | Grid of arrows showing total B everywhere (slow for many sources) |
| Animate needle smoothly | Smooth damped rotation vs. instant snap |

---

## Physics Notes

### Wire Field
For an infinite straight wire carrying current I at perpendicular distance r:
```
B = µ₀I / (2πr)
Direction: right-hand rule — curl fingers in direction of current, thumb points in B direction
```
The field at the compass is always **perpendicular to the line from wire to compass**.

### Circular Loop (on-axis)
For N turns of radius R, current I, at axial distance d from the loop centre:
```
B = µ₀ N I R² / [2(R² + d²)^(3/2)]
```
This is the **exact** on-axis formula. Maximum field is at d = 0 (loop centre).

### Solenoid (end, external approximation)
For a finite solenoid of length L, N total turns, radius R, at axial distance d from one open end:
```
n = N / L   (turns per metre)
B_end ≈ µ₀nI/2 · R²/(R² + d²)
```
This is a high-school approximation treating the end as a single-loop equivalent. At d = 0 (right at the opening), B = µ₀nI/2, which is exactly half the interior field — a well-known result.

### Test Scenario
Place one wire (**⊙ out**, I = 10 A) directly to the right of the compass (positive x). The wire's field at the compass points **north**, adding to Earth's field → needle stays north but B_total increases. Move the wire above (positive y): field now points **west** → needle deflects west.

---

## File Structure

```
magnetic-compass/
├── index.html    ← complete self-contained simulation
└── README.md
```
