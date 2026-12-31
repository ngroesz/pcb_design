# VERONICA IR emitter PCB — Rev B prototype

Editable KiCad 9-format project for the Lumileds LUXEON IR Compact 940 nm
(L1IZ-0940000000000) and LEDiL CA15902_VERONICA-SQ-SE side-emitting optic.
This is a prototype, not a released production design. The driver is external.

## Open the project
Extract the entire ZIP; keep the .pretty directory and fp-lib-table beside the
project files. Open Veronica_IR_Emitter.kicad_pro in KiCad 9, then open the
schematic or PCB editor. The PCB, schematic, and footprints were explicitly
converted to KiCad 9 native file formats (20241229 / 20250114). Validation was
performed by reopening the exported files in KiCad 10.0.8; a separate KiCad 9
executable was not available for a direct launch test.
The supplied footprint library is project-relative. D1 and J1 are the only
schematic components. J1 is two direct-solder lands, not a purchased connector. The four board-only
mechanical hole footprints are excluded from schematic parity, BOM and assembly.

## Mechanical interface
Measurements from the supplied binary STL meshes (assuming millimetres):
* turret_mast.stl: 22.50 x 22.50 mm overall XY; 18.50 mm overall Z height.
  The Z=3.5 mm top platform has a nominal 6.20 mm circular center opening.
* turret_mast_top.stl: 22.50 x 22.50 mm overall XY; 2.00 mm overall Z height.
  Its top opening is nominally 5.20 mm diameter.
* The platform outline center is (11.75, 11.75) in the original STL coordinates;
  the circular wire opening center is approximately (12.00, 12.00).
* The lens manufacturer's drawing gives a 22.50 x 22.50 mm outline; nominal lens
  height 11.4 mm (see drawing for adhesive and tolerance details).

PCB: 22.50 x 22.50 mm, nominal 1.0 mm thick, two layers, square corners.
The primary mounting plan is to replace the printed mast top cap with the board,
gluing the PCB underside to the flat main mast platform. The two underside wire
pads are inside the nominal 6.2 mm opening (no top-side wire protrusions).
Dry-fit the printed part first because print tolerances and solder/wire bend
radius affect clearance. The separate cap is optional; the smaller 5.2 mm
opening has much less clearance, so do not assume the wire joints will fit.

The board origin for alignment is the center of its outline, at KiCad
(50.000, 50.000). D1 package center is at (50.000, 50.265).
The emitter optical center is 0.265 mm toward the top from the package center,
per Lumileds AB190 Figure 3. The nominal chip center is therefore aligned
with the square PCB/lens center. A user-drawing circle marks the nominal main
mast wire opening, including its 0.25 mm offset on each axis. It is not a cutout.
Rev B adds four non-plated through holes (NPTH), H1–H4, for the lens locating
nubs. The 15.22 x 15.22 mm square pattern agrees with the lens mechanical
drawing and is independently measured in both supplied STL models. The main
mast has four 2.60 mm holes; the separate top cap has two diagonally opposite
2.60 mm holes. The PCB matches the main mast's four-hole pattern (allows either
diagonal orientation of the lens). The holes are not for screws.

  - Hole diameter: 2.60 mm, non-plated (matches the successful existing mast
    clearance holes, not a claim that the lens nub itself is 2.60 mm).
  - Hole centers: ±7.61 mm in each axis from PCB center, 3.64 mm from each
    adjacent board edge.
  - KiCad coordinates: H1 (42.39,42.39); H2 (57.61,42.39);
    H3 (42.39,57.61); H4 (57.61,57.61).
  - The mast STL hole pattern center is within 0.01 mm per axis of the intended
    PCB/lens square center. The lens's actual molded pegs have not been measured.
    Dry-fit before applying adhesive; ensure any peg projection below the PCB
    clears the original mast holes and that the lens has the intended standoff.
  - Eight thermal vias were relocated to avoid the new holes; the two-layer
    copper pours were refilled and retain 40 thermal vias total.

## Lens attachment
Place the lens on the board with all four sides aligned to the PCB.
Use the lens's intended adhesive tape or a compatible thin mounting adhesive
at the designated mounting face. Do not fill the optical cavity or press the
optic against the LED package. Verify the seated lens clears the nominal
0.90 mm-high LED (plus solder) without contact, and consult the manufacturer's
mechanical drawing/STEP before ordering. The lens and LED were not physically
test-fitted. Do not alter the designed adhesive standoff without checking optics.
Apply nonconductive adhesive sparingly to the underside perimeter/isolated glue
spots; keep the wire opening and exposed wire pads clear and provide strain
relief for both leads. Do not block ventilation unnecessarily. Ensure the
printed polymer and adhesive tolerate the measured operating temperature.

## Electrical and footprint details
* D1 L1IZ-0940000000000; 940 nm infrared.
* D1 pad 1 = cathode K (notched side); pad 2 = anode A. In PCB top view, K is
  left, A right. Confirm the actual package notch and manufacturer land pattern
  before assembly; manufacturer's bottom view is mirrored relative to PCB view.
* J1 pad 1 = regulated driver positive (LED_A); pad 2 = return (LED_K).
  The bottom-view silk labels '+' and '-' indicate the correct polarity.
* Each D1 nominal copper/mask opening is 0.49 x 1.75 mm, 0.25 mm gap,
  0.74 mm pitch. Paste rectangles are 0.44 x 1.65 mm. Source DS190 Figure 12.
  The custom footprint was reconstructed from published dimensioned drawing
  descriptions; compare to DRM3233 reference Gerbers or full-resolution
  manufacturer drawings before fabrication/assembly.
* The two isolated copper pours extend nearly to the PCB edges on both sides.
  40 plated 0.30 mm drill / 0.65 mm diameter vias connect like-net pours;
  tent vias both sides, no via-in-pad. Mask covers copper except solder lands.
* A 1.0 mm two-layer FR4 board is proposed, preferably 2 oz outer copper if the
  fab can reliably maintain the 0.25 mm pad gap and solder-mask registration.
  Otherwise 1 oz is a reasonable prototype choice, with thermal derating.
  Request ENIG finish rather than HASL for the tiny bottom-contact LED.
  Manufacturer AB190 recommends spreading copper and a ~0.10 mm stencil.
  Confirm the fab's specific copper/clearance/tenting and stencil capabilities.
* J1 is soldered manually from the underside after D1 assembly; the top side
  has no connector, resistor, or other component obstructing the optic.
* Order bare boards + stencil and use controlled reflow/hot-air with the
  manufacturer's profile, or have D1 assembled professionally. An iron alone
  cannot reliably solder its hidden contact pads.
* Power from a properly regulated constant-current source on the tank chassis.
  DO NOT connect J1 directly to a 5 V supply. The old 47 ohm resistor circuit is
  not a high-power driver for this emitter. Start with a current-limited supply
  at a conservative low current and increase only after testing the entire
  mounted assembly. No continuous-current rating for this actual glued assembly
  has been demonstrated. A small FR4 board bonded to plastic is not a heat sink.
  Monitor LED-area/board and printed-mast temperatures with a thermocouple,
  ensure junction-temperature derating, and use a heat-spreading mount if required.
  Invisible 940 nm output can present an eye hazard. Perform photobiological
  safety assessment of the complete optic/emitter before using around people.

## Checks and fabrication status
On reopening the converted KiCad 9 files with KiCad 10.0.8, ERC: 0 errors/warnings.
KiCad 10.0.8 DRC with schematic parity: 0 violations, 0 unconnected pads,
0 footprint parity issues. Reports included. Drill export confirmed four
2.600 mm non-plated drill hits at the coordinates above and 40 plated via hits.
Gerber plot was tested for
two discrete top mask openings and exact stencil rectangles. Manufacturing
outputs are not released: confirm the footprint against official reference
Gerbers, actual mechanical fit, thermal performance, and optical safety first.
KiCad's rule checks do not validate polarity on the physical part, physical
clearance with the lens, heat, or safety. The 3D previews show bare PCB;
no manufacturer LED or lens 3D model is linked.

## References
- LEDiL CA15902_VERONICA-SQ-SE, product datasheet and mechanical drawing:
  https://www.ledil.com/data/prod/Veronica/15902/15902-ds.pdf
  https://www.ledil.com/data/prod/Veronica/15902/CA15902_VERONICA-SQ-SE.pdf
- Lumileds LUXEON IR Compact product and manufacturer design resources
  (DS190, AB190, DRM3233 reference Gerbers, DRM2990 STEP):
  https://lumileds.com/products/infrared-emitters/luxeon-ir-compact-line/
- Lumileds DS190 (2018 copy, mechanical and solder pad drawings):
  https://luxeonstar.com/wp-content/uploads/documentation/ds190.pdf
- Lumileds AB190 (2019 assembly/handling and thermal guidance):
  https://www.luxeon.com/wp-content/uploads/files/AB190-luxeon-ir-compact-line-application-brief.pdf
- Lumileds AB191-4 (eye safety):
  https://otmm.lumileds.com/adaptivemedia/17897dc0449b31dfd49e3f49b465795f6d58285e
