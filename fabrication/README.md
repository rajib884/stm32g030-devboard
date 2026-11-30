# Fabrication

The authoritative design is the Altium project in [`../hardware/`](../hardware/). This folder documents the fabrication requirements and how to generate a complete output set.

## Board summary

| Parameter | Value |
|---|---|
| Board size | 52 × 40 mm |
| Layers | 4 copper layers |
| Stackup | Top signal / PWR plane / GND plane / Bottom signal |
| Core | 1.6 mm FR-4 |
| Prepreg | 2.8 mil (two plies) |
| Copper | 1 oz on all four layers |
| Gerber format | Gerber X2, metric |
| Drill format | Excellon, metric |

## Generating the fabrication set

1. Open [`../hardware/STM32_DevKit.PrjPcb`](../hardware/STM32_DevKit.PrjPcb) in Altium Designer 24.10.1 or newer.
2. Confirm the layer stack in **Design » Layer Stack Manager**: Top Layer, PWR, GND, Bottom Layer.
3. Run **Tools » Design Rule Check** and resolve any unexpected violations. The barrel jack `CN1` uses wide slot holes; confirm those against your fabricator's capabilities rather than treating them as a defect.
4. Generate Gerber X2 files with **File » Fabrication Outputs » Gerber Files**, using metric units and including all four copper layers:
   - Top Layer
   - PWR
   - GND
   - Bottom Layer
   - Top/Bottom Solder Mask
   - Top/Bottom Overlay
   - Top/Bottom Paste
   - Mechanical outline/assembly layers as required
5. Generate Excellon drill files with **File » Fabrication Outputs » NC Drill Files**, including plated and non-plated holes and slot holes.
6. Verify the output in a Gerber viewer: check the board outline, all four copper layers, solder mask, silkscreen, and drill alignment.
7. Send the complete set to your fabricator.

## Notes

- The repository does not include a BOM or pick-and-place file.
- The stackup above is taken from the Altium layer stack manager. Confirm finished thickness, copper weight, and surface finish with your fabricator before ordering.
- This design is provided as-is. Review the schematic, layout, and fabrication outputs before manufacturing.
