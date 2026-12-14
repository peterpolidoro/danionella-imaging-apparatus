# Danionella imaging chamber: reference summary

Compiled 2026-12-14 from the two papers and the model files in this repository, plus vendor
catalog lookups. It collects what is known about the published chambers so we can design our
own adult *Danionella cerebrum* imaging chamber while the original CAD files are unavailable.

Every number carries a tag saying where it came from:

| Tag | Meaning |
|---|---|
| **[stated]** | Written in the cited paper, supplement or protocol |
| **[STL]** | Measured from the model files in `models/`; exact to the model |
| **[photo]** | Estimated from Fig. 1 of Lam 2022 against its scale bars; roughly ±10% |
| **[catalog]** | From the vendor's current product page (2026 listing, not a 2022 snapshot) |
| **[inferred]** | An interpretation or outside knowledge; verify before relying on it |

## 1. Sources

In this repository:

| Item | What it is |
|---|---|
| `papers/dmm049753.pdf` | **Target design.** Lam 2022, *Disease Models & Mechanisms* 15:dmm049753, doi 10.1242/dmm.049753. Open access, CC BY 4.0. Fig. 1 (page 2) is the only figure of the hardware. |
| `papers/2025.05.13.653880v2.full.pdf` | Later preprint from the same lab: Misyuk et al., bioRxiv, doi 10.1101/2025.05.13.653880, version posted 2025-12-31. Uses the same chamber. All rights reserved. |
| `papers/nprot.2015.130.pdf` | **Original intubation chamber.** Xu, Volkery and Siekmann 2015, *Nature Protocols* 10:2064, doi 10.1038/nprot.2015.130. Machined chamber for an upright microscope, with dimensions. All rights reserved. |
| `papers/ANSI_SLAS_1-2004_…` to `4-2004_…`, `ASNI_SLAS_6-…` | ANSI/SLAS microplate standards: footprint, height, bottom outside flange, well positions, well bottom elevation. |
| `papers/fig1.jpeg` | A 256 × 256 pixel thumbnail of Lam's Fig. 1. Too small to measure from. |
| `models/zebrafish-intubation-chamber/intubation_chamber.stl` | Castranova chamber for a Tokai Hit INUB-TIZB heated stage. ASCII STL, 624 triangles. NIH 3D entry 3DPX-016689, CC BY. |
| `models/zebrafish-intubation-chamber/96w_Intubation_chamber.stl` | Same chamber with four arms for a 96-well plate holder. Binary STL, 704 triangles. Same entry. |
| `models/kirigami/Danionella SylGard Mold.stl`, `Mount.stl` | Mold and layout model from the kirigami restraint protocol (section 5.2). CC BY. |

Read but not kept in the repository:

- **Castranova et al. 2022**, *Development* 149:dev199667, doi 10.1242/dev.199667, and its
  supplement. The adult zebrafish chamber that Lam says informed the Danionella design. Not
  open access. Its model files are at <https://3d.nih.gov/discover/3dpx-016689>.
- **Akbari et al. 2022** and the **kirigami protocol** text (section 5).

Not available:

- **Lam's CAD files.** The paper says they are "available upon request" [stated]. Neither the
  paper's supplement nor the 2025 preprint shows the chamber. No GitHub, Zenodo or protocols.io
  deposit was found.

Sources still worth obtaining are listed in section 10.

Contacts for Lam's files besides the author: the 2022 acknowledgements credit Bonnie Freudinger
and Alexander Sherman of the Medical College of Wisconsin engineering core with "designing and
fabricating all components of the imaging chamber" [stated]. The 2025 preprint names Brandon
Tefft as the holder of that core's equipment grant [stated].

## 2. What matters most for our design

1. **Lam describes two different chambers**, one for inverted and one for upright microscopes.
   Which we build depends on the researcher's microscope.
2. **No dimension of the Lam chamber is published.** Everything in section 3.6 is estimated from
   photographs.
3. **The hardware is sized by a short parts list**: 2-56 and 4-40 nylon screws in tapped
   printed holes, a 1.65 mm stainless outflow tube, a 1.0 mm glass capillary, a 40 × 24 mm
   cover glass (inverted) or a 25 mm wide glass slide (upright).
4. **Danionella needs far less than zebrafish**: about 0.5 ml/min by gravity against 6 ml/min
   pumped, and a fish about 12 mm long. The Castranova chamber is a useful reference for stage
   fit and safety features, not for scale.
5. **Castranova's 96-well arms are not the nominal plate footprint.** They span 129.88 ×
   87.58 mm with a lower lip of 125.80 × 83.41 mm. Measure the actual stage insert before
   fixing our footprint.
6. **Lam immobilises with 4% agarose**; Castranova uses a sponge or weights and continuous
   tricaine. The agarose method is what makes the open, shallow Lam dish workable. The 2022
   paper used no anaesthetic during imaging; the lab's 2025 preprint adds tricaine to the
   intubation water for long runs.
7. **Material choice can kill the fish.** Another group reports that every UV-cured optical
   adhesive they tested was toxic to Danionella even after washing (section 5). Lam's parts are
   a UV-cured printed plastic that evidently worked, but how they were post-processed is not
   stated.
8. **The same chamber is still in use.** The lab's 2025 preprint cites it "as previously
   described" and adds no drawings, so the author remains the only source of the geometry.
9. **Vacuum outflow needs a fail-safe.** The original intubation protocol (section 5.3) cuts
   the inflow when vacuum is lost or the outlet blocks, and warns that gravity-fed systems need
   continuous watching. Lam describes no such safeguard.

## 3. Target design: Lam 2022

### 3.1 Principle

The fish is fully encased in 4% low-melt agarose on a glass window. A pulled glass capillary in
its mouth delivers a steady gravity-fed stream of fish water over the gills; a stainless tube
connected to house vacuum removes the water from the dish [stated]. A peristaltic pump kept the
fish alive but introduced motion artifact, so gravity feed replaced it [stated]. Mounting takes
under 10 minutes; fish were held more than 4 hours and remounted over days to weeks [stated].

### 3.2 Inverted-microscope chamber (Fig. 1A–D)

- **Base.** Footprint fits any stage insert that accepts a standard 96-well plate, or a Tokai
  Hit STX-E series insert [stated]. It carries the outflow tower and the arc slot for the
  inflow tower.
- **Insert.** A removable, concave, round dish with a cover glass bonded to its underside with
  RTV silicone, forming a watertight window. It sits in the base without adhesive so that an
  over-extended objective lifts the insert instead of breaking the glass [stated].
- **Cover glass.** 40 × 24 mm [stated]. Thickness is given as "no. 1" in Results and "No. 1.5"
  in Methods; see section 3.8.
- **Fish positioning.** Wedge-shaped spacers cut from silicone sheet hold the fish at the
  wanted roll angle before agarose is added [stated]. Fig. 1C shows two strips flanking the
  fish.
- In Fig. 1B the underside of the insert shows a rectangular pocket larger than the window,
  presumably the cover-glass seat [inferred].

### 3.3 Upright-microscope chamber (Fig. 1E–K)

- **Body.** A single round piece with a concave top and a diamond-shaped central opening
  [stated, photo].
- **Glass.** A glass slide permanently bonded into a pocket on the underside closes the
  opening and allows illumination from below to find the region of interest [stated].
- **Feet.** Eight rubber O-rings on the underside stop the chamber slipping on the stage
  [stated]. Their size is not in the parts list.
- **Specimen holder.** Cast in silicone from a printed mold. Two rows of wedge-shaped
  finger-like projections cradle the fish dorsal side up. The projections at one end are
  shorter for smaller fish, and each end has a head rest [stated].
- **Unexplained features** on the underside in Fig. 1G: two crescent-shaped recesses and two
  round blind holes of about 9 mm [photo]. Their purpose is not described.

### 3.4 Tube holders (both chambers)

- **Outflow tower.** A fixed block on a lug at the rim with an angled bore. The stainless tube
  passes through, angled down toward the dish, and is locked by a screw from above [photo].
- **Inflow tower.** A post carrying a grid of holes, mounted on a shoe that slides in an arc
  slot along the rim and locks with a screw through a slot in the side of the rim [photo].
- **Capillary clamp.** A small block screwed to the post at a chosen hole. It can pivot to set
  the capillary's pitch, and pinches the capillary with a screw [photo].
- The capillary position is adjusted, then secured "by tightening the retaining screw" [stated].
- The design holds one intubation tube, so one fish at a time [stated].

### 3.5 Fabrication and parts

Printing [stated]: ProJet 3500 HDMax (3D Systems) with VisiJet M3-X material. Threads were
tapped into pre-positioned holes after printing. Glass was bonded with Dow Corning 732 RTV
sealant, cured at least 24 hours.

| Part (paper's wording) | Catalog no. [stated] | What it is [catalog] | Key dimensions [catalog] |
|---|---|---|---|
| Capillary clamp screws | McMaster 94735A706 | Nylon pan-head Phillips screw | 2-56 × 3/16", head Ø 0.16" |
| Nylon screw holding outflow tube | McMaster 94735A719 | Nylon pan-head Phillips screw | 4-40 × 5/16", head Ø 0.215" |
| Tower set screws | McMaster 94613A113 | Nylon hex-head screw | 4-40 × 3/4" |
| Stainless-steel outflow tube | McMaster 2180T14 | 304 stainless hypodermic tubing, 16 gauge | OD 1.65 mm, ID 1.19 mm; sold in 1 ft or 3 ft |
| Glass capillary | WPI TW100F-3 | Thin-wall borosilicate, with filament | OD 1.0 mm, 76 mm long; ID 0.75 mm (not directly verified) |
| Soft tubing | McMaster 5186T12 | Tygon E-3603 PVC | ID 3 mm, OD 5 mm |
| Soft tubing | McMaster 3774N1 | Soft clear PVC | ID 1 mm, OD 3 mm |
| Reservoir | McMaster 7510A807 | 100 ml polypropylene syringe, Luer lock | Barrel OD 1.35", about 7" long |
| On/off valve | McMaster 7033T25 | Stopcock, Luer lock female to male | 1 3/8" long |
| Stand | Fisher 501042880 | Lab metalware set | not looked up |
| Aspiration canister | Fisher NC1636543 | Connected to house vacuum | not looked up |
| Silicone sheet for spacers (inverted) | McMaster 1460N32 | High-temperature silicone rubber sheet | 1/16" (1.59 mm) thick, 24 × 24"; durometer chosen at order (40A–70A); probably red |
| Cover glass (inverted) | Fisher 12-544-CP | Cover glass | 40 × 24 mm |
| Glass slide (upright) | McMaster 1149T11 | Plain microscope slide | 25 × 75 × 1 mm |
| Casting silicone (upright) | Silicones, Inc. XP-696 | Two-part platinum-cure RTV silicone | hardness not found |
| Sealant | Dow Corning 732 | RTV silicone | cure at least 24 h [stated] |
| Agarose | Genesee 20-104 | Low-melt agarose | used at 4% in E3 [stated] |

Consequences [inferred]:

- Printed holes for the capillary clamp are tap-drill size for 2-56 (standard #50, 1.78 mm);
  holes for the tower and outflow screws are tap-drill size for 4-40 (standard #43, 2.26 mm).
- The outflow tower bore must clear a 1.65 mm tube.
- 1 mm ID tubing matches the 1.0 mm capillary.
- The photographs show knurled thumb screws and a large slotted screw that match none of the
  three listed screws, so the parts list is incomplete or the photographed build differs.

### 3.6 Dimensions estimated from Fig. 1

All [photo] unless tagged otherwise. The scale bars are 1 cm in panels F–J, 0.5 cm in K and
2 mm in D. Panel G (underside, nearly square-on) gave the most reliable numbers; its 1 cm bar
is consistent with the 25 mm slide width seen in the same panel.

Upright chamber:

| Feature | Estimate |
|---|---|
| Body diameter | about 110 mm, plus a lug for the outflow tower and a rail on the inflow side (about 120 mm across those) |
| Body thickness at the rim | about 15–18 mm |
| Diamond opening at the glass | about 40 × 19 mm, rounded corners; wider at the top of the dish |
| Glass pocket on the underside | about 63 × 25 mm |
| O-rings | eight, about 14 mm OD with a 2.5–2.6 mm section, on an 87 mm circle at 45° spacing; consistent with AS568-110 [inferred] |
| Silicone specimen holder | about 39 mm long; blocks about 4 mm long on a 4.4 mm pitch; three blocks per half plus a head rest at each end |
| Holder mold | about 43 × 20 mm, stadium-shaped outline |
| Inflow post | about 9 mm square, about 28 mm tall (rough) |
| Stainless outflow tube | about 1.5 mm OD, in agreement with the 1.65 mm catalog value |

Inverted chamber:

| Feature | Estimate |
|---|---|
| Base footprint | 127.76 × 85.48 mm is the ANSI/SLAS plate standard [inferred]; the paper says only "standard 96-well plate" |
| Round body on the base | about 110 mm across, truncated to the plate width; it looks like the upright body adapted [inferred] |
| Insert diameter | about 70 mm |
| Window in the insert | about 24 × 12–13 mm |
| Silicone spacers | two strips, each about 15 × 5 mm in plan |

Fish and capillary, from the close-up in panel D (2 mm scale bar):

| Feature | Estimate |
|---|---|
| Fish width | about 1.8 mm at the eyes, about 1.9 mm at the abdomen |
| Capillary at the mouth | about 0.5 mm OD, tapering from about 0.8 mm a few millimetres back |
| Spacer arrangement | The two strips lie side by side, nearly touching, with the fish in the groove between them |
| Head overhang | The spacers stop about 2.5–3 mm short of the snout, so the head rests over bare glass |

### 3.7 Procedure parameters that constrain the design

All [stated] unless tagged.

- **Fish.** Adults about 12 mm long.
- **Flow.** About 500 µl/min, gravity-fed from a 100 ml syringe on a stand. Water is filtered
  through a ≤100 µm strainer so the capillary tip does not block. A full syringe therefore
  lasts about 200 minutes, and the most that can spill is 100 ml [inferred].
- **Capillary.** Pulled by hand over a Bunsen flame with forceps to the wanted angle and
  diameter; tip opened with a razor blade and fire-polished. The curve may need adjusting to
  the angle of the fish's mouth.
- **Agarose.** 4% low-melt in E3, held at 42 °C. Applied first over the body with the head
  free; the capillary is inserted once that sets; then the head is embedded. A small opening is
  made in the agarose above the gill slits to let water out.
- **Anaesthesia.** About 200 µM tricaine for induction only (about 52 mg/l by my conversion).
  None is needed during imaging.
- **Orientation.** Mounted under a stereomicroscope with top illumination. Dorsal, ventral and
  true lateral mounts are all reported.
- **Outflow.** The suction tube is attached to the canister after the chamber is on the stage.
- **Objectives used.** Nikon Ti2 with 4× (NA 0.2), 10× (0.45), 20× (0.75) air and 25× silicone
  (1.05). The 25× silicone objective has a short working distance, about 0.55 mm from memory
  [inferred], so the cover glass must be reachable by a wide objective nose.
- **Results.** More than 30 fish recovered after at least 1 h, at least ten after at least
  3 h; imaging to at least 240 µm depth with a 10× objective; no motion correction needed.

### 3.8 Inconsistencies in the paper

- **Panel references are swapped.** Results calls Fig. 1A–D upright and 1E–K inverted. The
  figure headers and legend show the reverse, and the figure is right.
- **Cover glass thickness.** "no.1" in Results, "No. 1.5" in Methods.
- **Slide length.** The catalog slide is 75 mm long but the pocket in Fig. 1G measures about
  63 mm, so the slide was probably cut down.
- **CAD renders against photographs.** The render shows a short block with a 2 × 4 hole grid
  and a forked clip; the photograph shows a taller post with a block clamp. The design was
  evidently revised.
- **Screws.** See the note under the parts table.
- **Casting silicone.** Printed as "Silicones, cat. no. INC, XP-696"; the maker is Silicones,
  Inc. and the product is XP-696.

### 3.9 What the 2025 preprint adds

Misyuk et al. image optic-nerve regeneration in adult *D. cerebrum* with the same chamber. All
points [stated].

- **Same hardware.** Adults are embedded "on a custom imaging chamber equipped with an
  intubation inflow tube ... as previously described (Lam, 2022)". No dimensions, drawings,
  photographs or files of the chamber are given.
- **Anaesthetic is now used during long imaging.** Fish are lightly anaesthetised in 65 µg/ml
  tricaine, and for long-term time-lapse the intubation water also carries 65 µg/ml tricaine.
  The 2022 paper used none during imaging.
- **Agarose.** 4% low-melt agarose in E3 buffered with 10 mM HEPES.
- **Microscope.** Still the Nikon Ti2 inverted spinning disk. Objectives now include a 40×
  water-immersion lens (NA 1.25 in Methods, 1.15 in the figure legends).
- **Second use of the printed holder.** For optic-nerve surgery the fish is "positioned on a
  custom 3-D printed (Lam 2022) holder at an oblique angle with the eye to be injured facing
  up", under a dissecting microscope with bottom illumination.
- **Fish size.** One imaged male was 1.34 cm long at 2.5 months.
- **Availability.** Materials and data "from the corresponding author upon request".

## 4. Ancestor design: Castranova et al. 2022

### 4.1 Principle

A 3D-printed outer chamber holds a commercial glass-bottomed chambered coverglass on an
inverted microscope. A peristaltic pump circulates aerated, warmed, tricaine-dosed water: one
small tube into the fish's mouth and two larger tubes out. The printed chamber acts as a
secondary containment around the glass dish and carries the overflow safety features.

### 4.2 What the paper states

- **Material and process.** Nylon 12, selective laser sintering, printed by Xometry. The
  material "must be watertight and inert".
- **CAD.** Designed in Google SketchUp Pro. The four stage arms are meant to be re-sized in
  CAD for other stages.
- **Two versions.** One for a Tokai Hit heated stage INUB-TIZB; one for any 96-well plate
  holder, for example Tokai Hit STZF-TIZWX-SET.
- **Glass.** Lab-Tek II single-well chambered coverglass, 155360.
- **Seal.** A small bead of silicone grease (SG-ONE 24708) around the edge of the coverglass,
  applied with a 12 cc syringe, then pressed into the opening. Fill with water to test for
  leaks. Too much grease can reach the glass or the objective.
- **Flow.** Four-channel peristaltic pump (WPI Peri-Star Pro); 15 rpm gives 6 ml/min. One
  pump drives inflow and both outflows so inflow cannot exceed outflow.
- **Pulsation.** A pulse dampener in line before the heater.
- **Temperature.** Tubing wrapped six times around a heat block at 57 °C gives 24–28 °C in the
  dish. A heated stage is not required.
- **Water level.** Set by the height of the outflow tube ends: fish submerged, dish not
  overflowing.
- **Inflow tube.** Held to the bottom of the dish with modelling clay; a short narrower piece
  of tubing in its end goes into the mouth.
- **Hold-down.** A sponge cut to fit on top of the fish, or for higher magnification a
  glass-bead-filled nitrile glove finger as a weight. No agarose.
- **Anaesthesia.** 168 mg/l tricaine for induction, 126 mg/l circulating.
- **Overflow protection, three layers.** Two redundant outflow tubes; a water sensor in the
  printed chamber that cuts power to the pump; a large emergency overflow port with a fitting
  sealed by a greased O-ring, draining to an empty 1 l bottle.
- **Cleaning.** 1:10 bleach through the system for at least 10 minutes, then two tap-water
  flushes. Pump tubing is replaced between uses.
- **Results.** 20 of 26 fish survived runs of at least 20 hours; six of six survived 3.5 hours.

### 4.3 What the supplement adds

Materials list (Table S1) [stated], with metric conversions added:

| Item | Part | Size |
|---|---|---|
| Chambered coverglass | Lab-Tek II 155360, single chamber, #1.5 glass | |
| Pump and supply tubing | Tygon 3350 | 3/32" ID × 7/32" OD (2.38 × 5.56 mm) |
| Small inflow tubing | Tygon 3350 | 1/32" ID × 3/32" OD (0.79 × 2.38 mm) |
| Mouthpiece | WPI flexible polyethylene tubing 504280 | 0.6 mm ID × 1.1 mm OD |
| Overflow tubing | Tygon S3 E-3603 | 1/2" ID × 3/4" OD |
| Outflow elbows | Kartell polypropylene elbow 64256 | 1/8" to 5/32" |
| Overflow fitting | Kartell polypropylene straight barb 64114, one end removed | 1/2" to 5/8" |
| Overflow gasket | O-ring from an ASTM D2000 kit | size not given |
| Tube couplers | WPI Luer-to-tubing assortment 504954 | |
| Seal | SG-ONE 24708 silicone grease | |
| Tube anchor | Dixon modelling clay DIX00740 | |
| Hold-down | Jaece Identi-Plugs L800-D foam, cut to fit | |
| Pump | WPI Peri-Star Pro PERIPRO-4L | |
| Pulse dampener | Masterflex 07596-20, or a plastic Erlenmeyer flask with fittings epoxied into drilled holes | |
| Heater | SH100 Mini Dry Bath with SWMINI-5 block | |
| Thermometer | Fisherbrand Traceable 15-081-111 | |
| Leak sensor | HydroCheck WasherWatcher or WaterWatcher alarm, modified | |
| Stages | Tokai Hit INUB-TIZB; Tokai Hit STZF-TIZWX-SET (96-well) | |

Points from the assembly guide (Fig. S1) that bear on design [stated]:

- **Seal.** Grease goes on the inside edge of the printed chamber (first use only) and on the
  outside edge of the coverglass. Leak-test by filling the printed chamber with water for a few
  minutes; the seal should also withstand gentle pressure from underneath.
- **Mouthpiece depth stop.** The mouthpiece is pushed into the small inflow tube and trimmed
  to protrude 3–5 mm. This stops it going too far into the mouth and damaging the oesophagus.
- **Mouthpiece height.** It should sit close to the glass without touching it. The glass
  bottom is delicate; the sides of the dish take the pressure when the clay is pressed in.
- **Water depth.** Set by the length of tube on the outflow elbows; fine adjustment by sliding
  the tube on the elbow or twisting the elbow.
- **Mounting station.** The fish is intubated under a stereo microscope "with adequate
  working distance to comfortably fit the chamber"; a 0.5× objective may be needed.
- **Transfer to the stage.** After moving the chamber, check that the mouthpiece is still in
  the mouth and that the outflow tubes did not shift.
- **Pump during mounting.** Run for a few minutes, then stop. The pulse dampener keeps pushing
  water for a while, so the dish can still overflow.
- **Leak sensor.** The alarm's sensor wires are cut, stripped and taped around a sponge that
  sits in the printed holder; the pump is plugged into the alarm.
- **Fish care.** No feeding on the day. Pressure on the abdomen of gravid females can kill
  them. Revive with clean water for about 15 minutes, watching for opercular and jaw movement.
- **Temperature.** Individual overnight runs stayed within 2 °C.

### 4.4 Geometry measured from the STL files

All [STL]. Units are millimetres. Both meshes are watertight. Coordinates are the files' own:
X along the fish, Y across, Z up, with the body spanning X 0 to 86, Y −66 to 0. The inflow end
is +X.

Body (identical in both files):

| Feature | Value |
|---|---|
| Overall body | 86.00 × 66.00 mm, main walls 40.00 mm high, tallest tab 52.08 mm |
| Outline | Irregular octagon: (0,−40) (29,−66) (57,−66) (86,−40) (86,−26) (57,0) (29,0) (0,−26) |
| Flats | 28.0 mm on the long sides, 14.0 mm on the ends, diagonals 38.95 mm at 41.9° to X |
| Wall thickness | 5.05 mm everywhere |
| Interior above the floor | Octagon 75.89 × 55.89 mm, 32.44 mm deep (Z 7.56 to 40.00) |
| Floor | 7.56 mm thick |
| Bottom locating lip | Lowest 1.75 mm is inset 2.04 mm all round: 81.91 × 61.91 mm |
| Dish pocket | 56.00 × 25.00 mm, from Z 2.05 to 7.56 (5.51 mm deep) |
| Objective window | 52.01 × 21.01 mm through the bottom 2.05 mm, leaving a 2.0 mm ledge |
| Notch at the inflow end of the pocket | Trapezoid 7.5 mm long, 13.0 mm wide narrowing to 7.95 mm, floor at Z 2.28 |
| Inflow hole | Ø 3.00 mm through the +X end wall, centre at Y −32.79, Z 38.76; boss above it 8.48 mm wide, top at Z 42.94 |
| Outflow holes | Two Ø 6.00 mm through the (−X, +Y) diagonal wall, centres (10.21, −20.24, 39.47) and (24.22, −7.68, 39.39), 18.82 mm apart; wall raised to Z 44.70 around them |
| Emergency overflow hole | Ø 18.00 mm through the (+X, +Y) diagonal wall, centre (70.35, −15.36, 38.92); wall raised to Z 52.08 over a 34.2 mm length |
| Overflow threshold | Bottom of the 18 mm hole is at Z 29.92, which is 22.4 mm above the floor |
| Water-sensor holder | Open frame on the inside of the −Y wall, inner 20.28 × 10.90 mm, walls 1.5–2.0 mm, Z 32.92 to 40.00 |
| Volume and area | 59.0 cm³, 258 cm² |

Ports against the tubes that pass through them:

| Port | Hole [STL] | What passes through [stated] | Fit [inferred] |
|---|---|---|---|
| Inflow | Ø 3.00 mm | Small inflow tubing, 2.38 mm OD | 0.6 mm diametral clearance |
| Outflow, two | Ø 6.00 mm | Tubing of 5.56 mm OD, if the supply tubing is also used for outflow | 0.4 mm diametral clearance |
| Overflow | Ø 18.00 mm | Barbed fitting, 1/2" to 5/8", retained by a greased O-ring inside the chamber | Fitting passes through; the 19 mm OD tubing does not |

Additional arms on the 96-well version:

| Feature | Value |
|---|---|
| Arms along X | 14.0 mm wide, 10.0 mm tall (Z 1.75 to 11.75), 21.94 mm long each |
| Arms along Y | 28.0 mm wide, 10.0 mm tall, 10.75 and 10.83 mm long |
| Span over the arms | 129.88 × 87.58 mm |
| Lower lip under each arm | 1.75 mm thick, ends 2.04–2.12 mm short of the arm tip and is 0.8–0.9 mm narrower per side |
| Span over the lower lips | 125.80 × 83.41 mm |
| Volume and area | 73.1 cm³, 297 cm² |

Reading of the arm geometry [inferred]: the upper span is about 2.1 mm larger than the
standard plate footprint (127.76 × 85.48 mm) and the lower lip about 2.0 mm smaller. So the
lips drop inside the holder opening to locate the chamber and the arm shoulders at Z 1.75 rest
on the holder. The glass then sits about 0.3 mm above the plane the shoulders rest on. This is
how that one holder was fitted, not a general rule.

File notes:

- The STL numbers are millimetres as exported from SketchUp. Many are not round (5.055, 7.56,
  52.08), consistent with the ASCII file's internal name "incubation chamber 9c resized".
- NIH 3D also offers GLB and Blender conversions of both files. They hold the same geometry
  and are not kept here. The GLB copies use the raw millimetre numbers although glTF's unit is
  metres, so some importers show them 1000 times too large.

### 4.5 What carries over to a Danionella chamber

Carries over [inferred]:

- The 96-well-holder idea, with a locating lip under the supports.
- A removable glass element sealed without permanent adhesive to the stage part.
- A thin floor under the glass (2.05 mm) and a wide window so objectives can reach it.
- Redundant outflow and a containment volume around the dish, with a port that drains away
  from the microscope before water can spill.
- A pocket for a leak sensor.
- Ports placed on angled walls so tubes leave clear of the objective turret and condenser.

Does not carry over [inferred]:

- Scale. The dish pocket is 56 × 25 mm for a zebrafish; Lam's window is about 24 × 12 mm.
- The 32 mm deep well. Lam's dish is shallow and concave so a stereomicroscope and forceps can
  reach the fish for intubation and agarose embedding.
- The pump loop, heater and pulse dampener. Lam's gravity feed removes pulsation at the source.
- Sponge or weight hold-down, replaced by agarose.
- The mouthpiece. A zebrafish takes a 1.1 mm OD tube; Lam's capillary is about 0.5 mm at the
  Danionella's mouth [photo].

## 5. Other published chambers and mounts

None of these is the design we are reproducing. They are here for their numbers and warnings.
Sections 5.1 and 5.2 hold adult Danionella; section 5.3 is the zebrafish chamber that started
the intubation approach.

### 5.1 Akbari et al. 2022

*iScience* 25:105191, doi 10.1016/j.isci.2022.105191, open access. Two- and three-photon
imaging of adult *Danionella dracula*, 11–18 mm long, on an upright microscope. Only the first
half of the methods was read; all points [stated].

- **Hold-down.** Fish stabilised on mountable putty (Loctite 1865809). No agarose.
- **Perfusion.** Through the mouth and over the gills at 1 ml/min from a peristaltic pump
  (Elemental Scientific MP2).
- **Water.** Oxygenated system water at 25 °C with 0.00185% benzocaine, from a 4 l reservoir.
- **Optics.** Thorlabs Bergamo II with an Olympus XLPLN25XWMP2 objective, NA 1.05.
- **Outcome.** All 14 fish survived and were re-imaged at 7 and 57 days.
- No chamber drawing, tube sizes or design files were found in the part read.

### 5.2 Kirigami restraint protocol

Wang, Wang, Wang, Jaggard and Mourrain, protocols.io, October 2025,
doi 10.17504/protocols.io.14egnrzr6l5d/v1. CC BY. Marked "in development". All points [stated].

- **Principle.** No agarose, no adhesive on the fish and no perfusion. The authors report
  restraint and imaging for more than 24 hours.
- **Mount.** Two Sylgard 184 "feet" cast in a 3D-printed mold are glued about 2 mm apart on a
  24 × 50 mm No. 1.5 cover glass with aquarium silicone sealant. The fish lies dorsal side down
  in the trough between them.
- **Restraint.** A wet strip cut from a Kimwipe, 4.5 mm × 90 mm, is threaded through itself
  over the fish. Too tight and the fish dies.
- **Imaging.** The glass is turned over into a 60 × 25 mm Pyrex dish of fish water, fish
  dorsal side up beneath the glass, on stainless nuts as spacers and weighted with stainless
  screws. Imaged from above on an upright two-photon microscope.
- **Toxicity warning.** "Avoid UV cured glues." Norland NOA68, NOA72 and NOA74, MasterBond
  LED405MED and UV10TKMED, and Bondic "are all toxic to Danionella". Pre-washing the cured glue
  helps but does not remove the toxicity.
- **Anaesthesia.** MS222 at 460 µM (120 mg/l) for 30–45 seconds. It stops the fish breathing,
  so time in it is kept to a minimum.
- **Stress.** Danionella are highly social and are stressed by isolation; one or two free fish
  in the dish help.
- **Materials in contact with the fish.** Sylgard 184, aquarium silicone, glass, stainless
  steel and paper.

The two files in `models/kirigami/`, measured [STL], in millimetres:

| Feature | Value |
|---|---|
| `Mount.stl` | Layout model: a 50 × 25 × 0.5 slab standing in for the cover glass, with the two feet on it. Watertight. |
| Each foot | 3.5 × 13.3 in plan, mirror images of each other; 2.2 tall in the layout model |
| Trough between the feet | 2.50 wide over the middle 5.1 of its length; flares to 5.1 wide at the head end; narrows to 1.0 at the tail end |
| `Danionella SylGard Mold.stl` | 25 × 25 × 8.5 block with a 21 × 21 recess 4.0 deep in the top and the two foot cavities through the 4.5 floor, which is why the protocol tapes one side |
| Mold mesh quality | Not watertight (44 non-manifold edges, inverted normals); repair before printing |

The protocol text says the feet go "~2 mm apart"; the layout model has 2.5 mm.

### 5.3 Xu, Volkery and Siekmann 2015

*Nature Protocols* 10:2064, doi 10.1038/nprot.2015.130, in `papers/nprot.2015.130.pdf`. The
original intubation method, for adult zebrafish of 2.5–4 cm on an upright confocal. All points
[stated]; the dimensions are from its Fig. 2.

- **Chamber.** Machined from Perspex on a CNC machine. Outside 92 × 45 mm, inside 76 × 41 mm.
  The side view marks heights of 18, 15 and 13 mm. A removable divider, 80 × 15 mm, splits it
  into two compartments for two fish. A 3 × 7 mm recess along the bottom locates it in the
  microscope's sample holder.
- **Outlet.** A stainless tube glued with cyanoacrylate into a horizontal hole about 11 mm
  above the floor. Its height sets the water depth so the fish stays covered.
- **Outflow.** By vacuum pump through a waste bottle and an overflow-protection flask.
- **Fail-safe.** A pressure switch on the vacuum line cuts power to the inflow pump if vacuum
  is lost (above −100 mbar) or the line blocks (below −250 mbar). Small pieces of agarose
  blocking the outlet are named as the likely cause of a spill.
- **Inflow.** Polyethylene tubing (BD Intramedic 427421) on a peristaltic pump at
  5.5–6 ml/min. For small fish the tubing is stretched to reduce its diameter and the end is
  blunted.
- **Intubation.** The tube goes 1–1.5 mm into the mouth, parallel to the jaw, neither high
  nor low, "to prevent strain on the fish head". It is held in a plasticine block at least
  15 mm long and one third to one half the chamber height.
- **Embedding.** 1% agarose, added up to the top of the belly. Afterwards agarose is removed
  around the head, from the heart to the anal fin, and over the region to be imaged.
- **Anaesthesia.** Induction in "1×" tricaine (about 170 mg/l by my conversion from their
  stock recipe), then 0.75× in the perfusate, at 28.5 °C, replaced every 12 hours. Runs of up
  to 48 hours.
- **Transfer.** Tubes are disconnected to carry the chamber to the microscope, reconnected,
  and taped to the microscope housing.
- **On gravity feed.** The authors say gravity-driven perfusion and removal is easier to set
  up but "requires continuous monitoring and is mostly suited for short periods".
- **On inverted use.** They suggest replacing the chamber floor with optical glass, with more
  care in handling and protection of the microscope against leaks.

## 6. Microplate footprint standard

From the ANSI/SLAS standards in `papers/`. All [stated]. These apply to a base meant to sit in
a 96-well plate holder.

| Quantity | Value |
|---|---|
| Footprint length | 127.76 mm, ±0.25 mm within 12.7 mm of the corners, ±0.5 mm elsewhere |
| Footprint width | 85.48 mm, same tolerances |
| Outside corner radius of the bottom flange | 3.18 mm ± 1.6 mm |
| Footprint | Continuous and uninterrupted around the base |
| Bottom flange height | Short 2.41 mm, medium 6.10 mm or tall 7.62 mm, each ±0.38 mm, measured from the resting plane |
| Bottom flange width at its top | At least 1.27 mm |
| Plate height | 14.35 mm ± 0.76 mm above the resting plane |
| Clearance under the wells | At least 1 mm from the resting plane to the outside bottom of the wells |
| 96-well grid | First well centre 14.38 mm from the left edge and 11.24 mm from the top edge |

The well-bottom-elevation standard defines terms and a measurement method only; it sets no
limit.

Against these numbers, the arms of the Castranova 96-well chamber (129.88 × 87.58 mm) are
outside the footprint tolerance by about 2 mm, and its lower lip (125.80 × 83.41 mm) is about
2 mm inside it [STL]. That chamber cannot seat in a nest cut for a standard plate; it must
rest on top with the lip inside [inferred].

## 7. Side by side

| | Lam 2022 | Castranova 2022 | Xu 2015 |
|---|---|---|---|
| Species, size | Adult *D. cerebrum*, about 12 mm | Adult zebrafish and cavefish | Adult zebrafish, 25–40 mm |
| Microscope | Inverted and upright versions | Inverted only | Upright only |
| Chamber parts | Base plus insert (inverted); body plus mold (upright); tower and clamp | One chamber | One chamber plus divider |
| Process, material | MultiJet print, VisiJet M3-X | SLS print, Nylon 12 | CNC machined, Perspex |
| Glass | 40 × 24 mm cover glass, or cut glass slide | Lab-Tek II chambered coverglass | None; water-dipping objective from above |
| Glass attachment | RTV silicone to a removable insert | Silicone grease into the chamber | Not applicable |
| Stage interface | 96-well footprint or Tokai Hit STX-E; O-ring feet on upright | Tokai Hit INUB-TIZB, or 96-well holder via arms | Recess fitting the Leica z-galvo sample holder |
| Inflow | Pulled 1.0 mm glass capillary, gravity feed | Tygon tube with a 1.1 mm tip, peristaltic pump | Polyethylene tube, peristaltic pump |
| Flow rate | about 0.5 ml/min | 6 ml/min | 5.5–6 ml/min |
| Outflow | One stainless tube to house vacuum | Two tubes on the same pump | One stainless tube to a vacuum pump |
| Tube holding | Printed towers with screws | Clay, wall holes, elbows | Plasticine, adhesive tape |
| Immobilisation | 4% low-melt agarose, silicone wedges or cradle | Sponge or glass-bead weight | 1% agarose |
| Anaesthetic while imaging | None in 2022; 65 µg/ml tricaine for long runs in 2025 | 126 mg/l tricaine | 0.75× tricaine |
| Temperature control | None described | Heat block on the inflow line | Water bath and microscope incubator, 28.5 °C |
| Overflow protection | Insert lifts if the objective over-extends; no other feature described | Dual outflow, water sensor cutting the pump, emergency overflow port | Vacuum pressure switch cutting the pump |
| Longest runs reported | More than 4 h | At least 20 h | Up to 48 h |

## 8. Implications for our version

These are suggestions [inferred], not published requirements.

- **Start from the microscope.** Inverted or upright decides the variant. For an inverted
  stage, measure the insert opening and ledge before choosing a footprint; do not assume the
  nominal plate size will seat.
- **Keep the glass on a removable insert** for the inverted version. It protects the
  objective and lets a damaged window be replaced without reprinting the base.
- **Design for threads tapped after printing**: 2-56 for the capillary clamp, 4-40
  elsewhere. Leave enough wall around each hole for a tapped thread in the chosen material.
- **Make the tube towers separate parts**, as in the photographs, so their height and hole
  pattern can be iterated without reprinting the body.
- **Consider borrowing Castranova's safety features.** Lam's open dish sits directly over the
  objective with only vacuum aspiration removing water. A raised rim, a drain port or a
  leak-sensor pocket would be cheap to add.
- **Plan for a blocked or failed outflow.** Xu names loose agarose as the usual cause. With a
  gravity feed there is no pump to switch off, so the options are a valve on the feed line
  driven by a vacuum or leak sensor, or relying on the small reservoir: Lam's 100 ml syringe
  limits a spill to 100 ml.
- **For an inverted-stage base, design to the plate standard** (section 6): 127.76 × 85.48 mm
  with corner radii near 3.2 mm, and decide deliberately whether the base seats in the nest or
  rests on top with a locating lip as Castranova's does.
- **Expect short working distances.** The lab now uses a 40× water-immersion objective on the
  inverted microscope, so the fish must lie directly on a No. 1.5 cover glass that a wide
  objective can reach from below.
- **The upright version doubles as a surgery platform** under a dissecting microscope with
  light from below, which is a reason to keep its glass floor clear.
- **Print material must be watertight and safe for fish.** UV-cured adhesives are reported
  toxic to Danionella (section 5.2), and stereolithography resin parts killed zebrafish embryos
  unless given an hour of UV post-cure (Oskui et al. 2015, doi 10.1021/acs.estlett.5b00249).
  Ask how the original parts were post-processed, and consider a soak test with spare fish
  water before any animal work.
- **Materials used in contact with Danionella in these sources**: glass, stainless steel,
  Sylgard 184, aquarium silicone sealant, Dow Corning 732 sealant, cast XP-696 silicone and
  low-melt agarose. On agarose the sources differ: Lam reports full recovery after hours in
  it, while the kirigami authors say agarose can adversely affect fish health.
- **Keep the chamber low.** The 52 mm zebrafish chamber needs a stereo microscope with extra
  working distance for mounting. A shallow dish, as in Lam's design, avoids this.
- **Size tube holes about 0.4–0.6 mm over the tube**, as the zebrafish chamber does.
- **Give the capillary a depth stop or a fine adjustment**, since over-insertion injures the
  fish and the capillary must stay put when the chamber is carried to the microscope.
- **Casting the silicone holder.** Platinum-cure silicones can fail to cure against some
  printed resins. Lam's worked in a VisiJet mold; test ours before relying on it.
- **Hold-down geometry.** The 1.6 mm spacer sheet and the roughly 4 mm cradle blocks are both
  on the scale of the fish body; both will need tuning to the researcher's fish. Reference
  widths: the fish is about 1.8–1.9 mm wide [photo] and the kirigami trough is 2.5 mm [STL].
- **Capillary alignment.** Xu's rule for zebrafish is 1–1.5 mm into the mouth, parallel to
  the jaw. For a fish a third the length the insertion is well under a millimetre, so the
  clamp needs fine control of both height and angle.

## 9. Open questions

For the author:

1. Which file formats are available, and can we have STEP or native CAD as well as STL?
2. Which revision is current: the rendered tower or the photographed one? Has the chamber
   changed since 2022?
3. Cover glass thickness, No. 1 or No. 1.5?
4. Was the glass slide cut, and to what length?
5. O-ring size, and the purpose of the recesses on the upright chamber's underside?
6. Which screws are the knurled thumb screws and the large slotted screw?
7. Silicone sheet durometer for the spacers?
8. How were the printed parts cleaned and cured before use with fish?
9. Is there any safeguard against the outflow blocking, and how often does it happen?

For the researcher:

1. Inverted or upright microscope, and which stage insert?
2. Which objectives, and their working distances?
3. Mount orientation needed: dorsal, ventral or lateral?
4. Size range of the fish to be imaged?
5. Is house vacuum available at the microscope for the outflow?

## 10. Sources still worth obtaining

The published record is now largely exhausted: the 2025 preprint, the Xu protocol, the plate
standards and the kirigami files have all been read. What remains, in rough order of value:

1. **Fig. 1 of Lam 2022 at full resolution.** The copy embedded in the PDF is 1320 × 1604
   pixels, and `papers/fig1.jpeg` is a 256 × 256 thumbnail. On the journal page
   (<https://doi.org/10.1242/dmm.049753>) look for a "View large" or "Download slide" link. It
   only helps if it is larger than the PDF copy.
2. **Once the microscope is known:** the maker's drawing of the stage insert, and the working
   distance and nose diameter of each objective to be used.
3. **The material data sheet and safety data sheet for VisiJet M3-X**, and for whatever
   material we print in.
4. **Supplementary Fig. 1 of Xu 2015**, the wiring plan for the vacuum pressure switch, if we
   want that fail-safe.
5. **Supplementary figures of Akbari 2022** (S1–S4), which may show their mounting.

## 11. How the numbers were obtained

- **Paper text and figures.** Extracted from the PDFs; Fig. 1 of Lam 2022 is a single 1320 ×
  1604 pixel image at 300 ppi.
- **Photo estimates.** Edges were located from pixel brightness profiles and converted with
  the panel's scale bar. Panel G is nearly square-on; panels C and F are oblique, so numbers
  from them were corrected for foreshortening and are rougher.
- **STL measurements.** Vertices were read directly; cross-sections were cut at fixed X, Y and
  Z planes and circular holes fitted from their edge loops.
- **Catalog data.** McMaster-Carr product pages, fetched 2026-12-14.
- **Supplement.** Table S1 was extracted as text; the assembly guide is two image pages and was
  read from the images.
- **Xu 2015 dimensions.** Read from the labels printed on the photographs in its Fig. 2.
- **Kirigami files.** Measured the same way as the zebrafish STLs. The mold mesh is not
  watertight, so its cavity depths are read with less certainty.
