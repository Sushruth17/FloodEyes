# Reference heights

These are the heights Gemini uses as rulers when it estimates flood depth. They live in
[`backend/cities/blr.yaml`](../backend/cities/blr.yaml) (`reference_heights`), measured in centimetres from the road
surface.

**Status: none of these values is verified.** Every entry has `verified: false`. Do not flip that
flag until a person has checked the value with a tape measure or a primary source. A wrong value here
makes depth estimates wrong, and the false-safe rate is the number that matters.

How to read the Source column:
- A link means I found something relevant. It is *not* verification. Where the number is my own
  arithmetic from a tyre size, the cell says so.
- "No reliable source found" means exactly that. I did not search for every entry, so these may well
  have sources.

## Findings that need your attention
- **Auto-rickshaw wheel (48 cm):** a 4.00-8 tyre works out to roughly 40–42 cm by my estimate, so the
  current value may be too high.
- **Footpath kerb (20 cm, range 15–30):** the only standard I found gives 15 cm as a *maximum* for new
  design. The range needs local measurement.
- **Scooter seat top:** published seat heights for the Activa disagree by about 7 cm.

| Object | Value (cm) | Range (cm) | Source | How to measure | Verified |
|---|---|---|---|---|---|
| car tyre, hatchback/sedan (top of tyre) | 60 | 56–66 | Derived from tyre size, not a published height: 185/65 R15 gives 2×0.65×185 + 15×25.4 ≈ 622 mm ([Swift tyre sizes](https://www.spinny.com/blog/maruti-suzuki-swift-tyre-guide-size-price-recommended-pressure/)); base Swift 165/80 R14 gives ≈ 620 mm. Loaded tyres sag a little. | Park unladen on level ground, measure from road to the highest point of the tyre with a tape and a straight edge. Do 3 cars of different models. | False |
| car wheel hub centre | 30 | 28–33 | No reliable source found. | Tape from road surface to the stated point, vehicle unladen on level ground. Measure 3 vehicles of different models and record the spread. | False |
| car front bumper, bottom edge | 22 | 17–28 | No reliable source found. | Tape from road surface to the stated point, vehicle unladen on level ground. Measure 3 vehicles of different models and record the spread. | False |
| car door bottom edge / sill | 35 | 30–42 | No reliable source found. | Tape from road surface to the stated point, vehicle unladen on level ground. Measure 3 vehicles of different models and record the spread. | False |
| car headlight centre | 70 | 60–80 | No reliable source found. | Tape from road surface to the stated point, vehicle unladen on level ground. Measure 3 vehicles of different models and record the spread. | False |
| SUV tyre (top of tyre) | 72 | 68–78 | No reliable source found. | Tape from road to the top of the tyre, vehicle unladen on level ground. | False |
| scooter wheel (top of tyre) | 46 | 42–50 | Derived: Activa front tyre 90/90-12 gives 2×0.9×90 + 12×25.4 ≈ 467 mm (tyre size from [Honda brochure](https://www.honda2wheelersindia.com/assets/pdf/E-Brochure_Activa.pdf)). Rear 90/100-10 gives ≈ 434 mm. | Tape from road to the top of the front tyre, scooter upright on its wheels, rider off. Measure front and rear separately. | False |
| scooter floorboard | 25 | 20–30 | No reliable source found. | Tape from road surface to the stated point, vehicle unladen on level ground. Measure 3 vehicles of different models and record the spread. | False |
| scooter / motorcycle seat top | 78 | 74–82 | Seat height sources disagree for the Activa 6G: 692 mm, 764 mm and 765 mm ([Autocar India](https://autocarindia.com/compare-bikes-amp/honda-bikes-activa-6g-deluxe), [Team-BHP](https://www.team-bhp.com/new-bikes/honda/activa-6g/specifications/), [ZigWheels](https://zigwheels.com/newbikes/faqs/what-is-the-seat-height-of-honda-activa-6g)). Not a reliable single source. | Tape from road to the seat top at its lowest point, bike on its wheels (not on the stand). | False |
| motorcycle wheel (top of tyre) | 62 | 58–66 | No reliable source found. | Tape from road to the top of the tyre, vehicle unladen on level ground. | False |
| auto-rickshaw wheel (top of tyre) | 48 | 44–52 | Tyre is 4.00-8 ([Bajaj RE specs](https://bajajauto.com/three-wheelers/re/specifications)). My rough arithmetic for a 4.00-8 tyre gives about 40–42 cm, **below the 48 cm in blr.yaml**. This is an estimate, not a published figure, so measure it. | Tape from road to the top of the front wheel, vehicle unladen on level ground. | False |
| auto-rickshaw cabin floor | 42 | 36–48 | No reliable source found. | Tape from road surface to the stated point, vehicle unladen on level ground. Measure 3 vehicles of different models and record the spread. | False |
| city bus wheel (top of tyre) | 102 | 96–108 | No reliable source found. | Tape from road to the top of the tyre, vehicle unladen on level ground. | False |
| city bus first entry step | 40 | 32–48 | Indicative only: a tender document lists a first step of at most 400 mm for low-floor buses and a 650 mm floor for semi-low-floor buses ([Amritsar bus spec](https://amritsarcorp.com/Vol_II%20A%20-%20Bus%20Specs.pdf), not BMTC-specific). Check BMTC tender documents. | Tape from road to the top of the first step at the front door, bus on level ground. | False |
| bicycle wheel (top of tyre) | 68 | 64–72 | No reliable source found. | Tape from road to the top of the tyre, vehicle unladen on level ground. | False |
| footpath kerb top | 20 | 15–30 | IRC:103-2012 §6.1.4 says kerb height should not exceed 150 mm, as quoted by [ITDP](https://www.itdp.org/wp-content/uploads/2014/07/Footpath-design-131030.pdf) (I did not read the standard itself). That is a design maximum, so it does **not** support the 20 cm value or its 15–30 cm range. Real kerbs vary. | Measure at least 20 kerbs on the target flood-prone roads with a tape and a straight edge, record the spread. | False |
| adult ankle | 10 | 8–12 | IS 15836 (Part 3):2024 gives ankle height 95 mm at the 95th percentile ([BIS draft](https://services.bis.gov.in/tmp/F1PGD15224452_21112024_1.docx), second-hand via search summary, not read in full). | Measure from floor to the ankle bone on several adults with a tape. | False |
| adult mid-shin | 30 | 25–35 | No reliable source found. | Measure the stated body point from the floor on several adults standing barefoot, record the spread (use the local population, not a foreign table). | False |
| adult knee | 50 | 45–55 | No reliable source found. | Measure the stated body point from the floor on several adults standing barefoot, record the spread (use the local population, not a foreign table). | False |
| adult mid-thigh | 70 | 62–78 | No reliable source found. | Measure the stated body point from the floor on several adults standing barefoot, record the spread (use the local population, not a foreign table). | False |
| adult waist | 100 | 92–110 | No reliable source found. | Measure the stated body point from the floor on several adults standing barefoot, record the spread (use the local population, not a foreign table). | False |
| adult chest | 130 | 120–140 | No reliable source found. | Measure the stated body point from the floor on several adults standing barefoot, record the spread (use the local population, not a foreign table). | False |
| standard traffic cone | 75 | 70–76 | No reliable source found. | Tape from road surface to the stated point, vehicle unladen on level ground. Measure 3 vehicles of different models and record the spread. | False |

## Measuring protocol
1. Level, dry ground; vehicle unladen with normal tyre pressure.
2. Use a steel tape and a straight edge or spirit level; measure from the road surface to the point.
3. Measure at least 3 examples of each object and record every reading, not only the average.
4. Put the mean in `height_cm` and the observed min/max (with a margin) in `range_cm`.
5. Only then set `verified: true`, and note who measured it and when in the commit message.
