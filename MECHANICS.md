# Cyberpunk Survival Tower Defense - Core Mechanics

## 1. NEON GRID SYSTEM

### Grid Architecture
- **Hexagonal Node Layout** with 5 initial nodes (1 core + 4 perimeter)
- **Grid Expansion Formula**: 
  ```
  nodes = 5 + floor(wave_number / 3)
  wave_interval = 60 * e^(-0.08 * (nodes - 5))
  ```
  *Example: At wave 9 (11 nodes), interval = 60 * e^(-0.48) ≈ 37s*

- **Pulse Mechanics**:
  - Nodes pulse in 3s cycles (blue→purple→red)
  - Tower effectiveness boosts during matching pulse phase:
    ```
    damage multiplier = 1 + 0.25 * sin(2π * t / 3)
    ```

## 2. DYNAMIC RESOURCE MANAGEMENT

### Dual-Neon Economy
| Resource | Generation | Primary Use | Critical Threshold |
|----------|------------|-------------|---------------------|
| Blue Neon (Φ) | 0.8 + 0.2 * shield_nodes | Shield generation | Φ < 15 → 25% speed penalty |
| Red Neon (Δ) | 1.2 + 0.3 * offense_nodes | Tower damage/upgrade | Δ < 10 → 40% cooldown penalty |

### Allocation System
- **Energy Conversion**:
  ```
  Δ → Φ: cost = 1.2Δ (80% efficiency)
  Φ → Δ: cost = 1.5Φ (65% efficiency)
  ```
- **Critical Balance Formula**:
  ```
  optimal_ratio = 0.7 * (wave_number / 15) + 0.3
  ```
  *Players maintaining ratio within ±15% gain 5% resource bonus*

## 3. TIME-COMPRESSED WAVES

### Wave Progression Model
| Wave | Drones | Speed | Time Pressure |
|------|--------|-------|----------------|
| 1-5  | 8-12   | 1.0x  | Steady         |
| 6-10 | 15-22  | 1.4x  | Rush           |
| 11+  | 25+    | 1.9x  | Critical       |

- **Time Pressure Calculation**:
  ```
  time_remaining = base_interval * (0.85)^(active_towers)
  ```
  *More towers = faster wave spawning*

## 4. CHROMA POWER-UP SYSTEM

### Fragment Collection
- Dropped by defeated drones (1-3 fragments/wave)
- **Color Mechanics**:
  | Color | Collection Goal | Effect |
  |-------|-----------------|--------|
  | Blue  | 15 fragments    | +15% Φ generation |
  | Red   | 20 fragments    | -20% tower cooldown |
  | Purple| 10 fragments    | Pulse cycle -0.5s |

- **Combo Bonus**:
  ```
  if collected ≥5 of same color: damage += 0.5 * wave_number
  ```

## 5. MOBILE-OPTIMIZED CONTROLS

### Interaction Model
1. **Placement**: Single tap on grid node
2. **Rotation**: Swipe direction (45° increments)
3. **Resource Shift**: Double-tap screen edge (left=Φ focus, right=Δ focus)

### One-Tap Optimization
- **Smart Tower Selection**:
  ```
  if (Φ < 20 && Δ > 30) → auto-select shield towers
  if (Δ < 15) → auto-highlight conversion nodes
  ```
- **Swipe Tolerance**: ±15° gesture recognition for rotation

## GAMEPLAY FLOW

1. **Setup Phase** (0:00-0:15):
   - Place initial towers on pulsing grid
   - Balance first Φ/Δ allocation

2. **Wave Defense** (0:15-4:30):
   - Defend against accelerating drone waves
   - Collect chroma fragments during combat
   - Adjust tower rotation based on drone paths

3. **Compression Phase** (4:30-end):
   - Critical resource management as time pressure peaks
   - Activate color combos for final defense
   - Survival measured in "Neon Seconds" (time survived beyond wave 15)