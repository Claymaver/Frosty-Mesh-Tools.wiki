# Decimation Presets

Presets provide quick configurations for common LOD scenarios.

---

## Preset Comparison

| LOD | High Quality | Medium | Aggressive |
|-----|--------------|--------|------------|
| LOD0 | 100% | 100% | 100% |
| LOD1 | 50% | 50% | 40% |
| LOD2 | 40% | 38% | 30% |
| LOD3 | 30% | 26% | 20% |
| LOD4 | 20% | 14% | 10% |
| LOD5 | 10% | 2% | 1% |

---

## High Quality

**Settings:** LOD1 = 50%, Step = 10%

**Best for:**
- Hero characters
- Main protagonists
- Frequently viewed meshes
- Cutscene characters

**Characteristics:**
- Gentle reduction curve
- LOD5 still has decent detail
- Larger file sizes

---

## Medium

**Settings:** LOD1 = 50%, Step = 12%

**Best for:**
- Standard NPCs
- Common enemies
- General gameplay meshes

**Characteristics:**
- Balanced quality/size
- Good all-around choice
- LOD5 is very low poly

---

## Aggressive

**Settings:** LOD1 = 40%, Step = 10%

**Best for:**
- Background characters
- Distant objects
- Performance-critical mods
- Large batch replacements

**Characteristics:**
- Significant poly reduction
- Smaller file sizes
- May show decimation artifacts up close

---

## Custom

Set your own values:

- **LOD1 Ratio:** Starting point (0.01 - 1.0)
- **Ratio Step:** Reduction per level (0.01 - 0.5)

**Formula:**
```
LOD0 = 100%
LOD1 = LOD1 Ratio
LOD2 = LOD1 - Step
LOD3 = LOD2 - Step
...
```

**Example:** LOD1 = 0.6, Step = 0.15
```
LOD0 = 100%
LOD1 = 60%
LOD2 = 45%
LOD3 = 30%
LOD4 = 15%
LOD5 = 1% (minimum)
```

---

## Choosing a Preset

| Scenario | Recommended |
|----------|-------------|
| Main character | High Quality |
| Supporting NPC | Medium |
| Background crowd | Aggressive |
| Vehicle (detailed) | High Quality |
| Vehicle (background) | Medium |
| Prop/object | Medium or Aggressive |

---

## Tips

- Start with High Quality and reduce if needed
- Check each LOD level visually with **Isolate LOD**
- Use **Update Ratios** to adjust without regenerating
- Higher LODs (4-5) are rarely seen up close
