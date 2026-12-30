# Kettle-Boil Meter Clip That Numbers Each Appliance and Shows What It Costs on Prepaid Power

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Unsupervised Learning](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=unsupervised-learning)

---

### Why We Invented This Technology
Families on prepaid electricity watch one number fall and cannot see which appliance is draining it, so they check the meter, guess, unplug things and sometimes sit in the dark. The burden falls mostly on low-income households. I found no reliable global count, but the UK alone had about 4.3 million electricity prepayment users in 2022, and Ofgem's 2021 survey put self-disconnection at 21%, with both lack of money and not noticing a low balance as causes ([UK Parliament briefing](https://researchbriefings.files.parliament.uk/documents/CDP-2022-0236/CDP-2022-0236.pdf)). In one prepaid-meter study, exhausted credit had cut off 38% of the sample, and 35% of households in low-income Kwacha gave up certain appliances, notably cookers ([AIMS Energy study](http://www.aimspress.com/fileOther/HTML-OLD/energy/20140303.htm)). Most days the harm is small, but it can become spoiled food, missed cooking, unlit evenings and money lost to a faulty fridge or water heater. If nothing changes, the households least able to absorb waste will keep paying for it blindly. The best current options are the meter's own display, switching things off one by one, plug-in watt meters and whole-home energy monitors. The first two are slow and miss appliances that cycle on and off, plug-in meters check one socket at a time and miss hard-wired loads, and whole-home monitors generally cost more than these families can spare, need installation inside the electrical panel, and often struggle to name appliances. This fits unsupervised learning because the task is to separate one mixed signal into its sources when nobody has labelled the appliances. The figures come from search excerpts and should be checked against the originals before publication.

### The Innovation
## Abstract
A battery clip on a prepaid meter's flashing light shows, in money, what each appliance costs per day, and beeps when one starts wasting credit. Standard advice for measuring a small appliance is to switch everything else off. This design inverts that: boil the kettle. The kettle's steady load makes the meter flash roughly every two seconds, so small appliances can be measured in seconds while the home stays on. Nobody types appliance names. The clip gives each load a number, and the matching sticker goes on the appliance. A negative-feedback ledger keeps the total tied to metered energy and reads waste from its own correction. It needs no internet, electrician, phone or labelled data.

## Background & Prior Work
Optical load monitoring from meter LED blinks is published ([optical-sensor NILM](https://www.researchgate.net/publication/4078327_Nonintrusive_appliance_load_monitoring_based_on_an_optical_sensor)), as is unsupervised disaggregation ([Zhao et al.](https://strathprints.strath.ac.uk/72013/1/Zhao_etal_AE_2020_Non_intrusive_load_disaggregation_solutions.pdf)). Flash-timing guides treat a kettle as a disturbance ([REUK](http://www.reuk.co.uk/wordpress/solar/flashing-led-on-electricity-meter/)) or a calibration check ([Bluegrays](https://bluegrays.com/en/blog/esp32-read-electricity-meter)). None found uses it as a deliberate measuring bias.

The incumbent is glancing at the meter and guessing, or at best using plug-in watt meters. Against plug-in meters, the clip should cost about one-tenth as much for six appliances, and it also covers hard-wired water heaters, which they cannot.

*Basis: plug-in meter about $12 (recalled) × 6 = $72; clip about $7 delivered (estimate); 72 ÷ 7 ≈ 10. One $12 meter moved around narrows the price gap, but it watches only one socket at a time.*

## Competitive Landscape & Strategic Edge
Whole-home monitors such as Sense and Emporia Vue (recalled) use current clamps in the electrical panel plus Wi-Fi, which excludes most renters and offline homes. Patented disaggregation systems infer appliance signatures from whole-house data ([US10460274B2](https://patents.google.com/patent/US10460274B2/en?oq=10%2C460%2C274)). Some prepaid keypads display live load through a code, which is free and useful, but they keep no per-appliance account.

The shared blind spot is treating the household as a passive signal and then asking users to label the results. A household can briefly improve its own signal at almost no cost, because it was going to boil water anyway. Numbering the appliance is also easier than naming a cluster.

## Core Concept
**1. The diagnostic boil.** A meter with constant K (impulses/kWh) flashes at intervals of

t = 3,600,000 / (K·P) seconds, where P is total watts.

At K = 1000, a 100 W fridge alone flashes every 36 s. With a 2,000 W kettle running, flashes come every 1.8 s, and adding the fridge shortens that to 1.71 s. A ten-second window spans five or more intervals, enough to see the change. The principle comes from fusion research, where a diagnostic neutral beam is injected into plasma so that it emits light that can be measured. Here the kettle is the beam. It improves speed, not inherent accuracy, and it lets everything else stay on.

**2. Setup in one or two boils.** The user sticks the clip over the LED and enters K from the meter face, then the money paid and kWh received from the last token slip. Then:

1. Start a full kettle and press BOIL. The clip waits for five steady intervals.
2. Put sticker 1 on a running appliance. Switch it off for 10 s, on for 10 s, then off for 10 s.
3. The clip answers with one beep, meaning "this is number 1". No beep means repeat.
4. Switch it back on and continue with sticker 2, and so on.

The wattage is ΔP = |(P_A + P_C)/2 − P_B|, where A, B and C are the three windows. This cancels linear drift in mains voltage. Heating 1.5 L by 80 °C takes about 502 kJ, or roughly 4.5 minutes at 2 kW with losses, which is time for about four to six appliances. The hot water is then used.

Fridges and freezers are switched off once only, while humming, and left off for at least five minutes to protect the compressor. Water heaters (geysers) and cookers are large enough to be numbered without the kettle, and should be tested separately to avoid overloading the supply.

**3. The null-seeking ledger.** Between boils, the clip runs a small model of the home: a baseload b plus numbered loads P_k with on/off states s_k.

- Predicted power: P̂ = b + Σ s_k·P_k
- Energy per flash: q = 3,600,000/K joules
- Error at each flash: ε = P̂ − q/Δt, where Δt is the measured interval

A small error trims the baseload: b ← b − g·ε, with g = 0.3. Under constant load the error shrinks by (1 − g) per flash, so the loop is stable for 0 < g < 2.

If |ε| exceeds the larger of 30 W or 5% of P̂ on two consecutive flashes, the clip declares a switching step and flips the numbered load whose wattage matches within 15%. If a flash is overdue by 30%, power has fallen, and q divided by elapsed time gives its upper limit. Every flash's energy is shared among active loads in proportion to P_k, with the remainder going to row 0, "everything else". The rows therefore always sum to the metered energy.

**4. Finding unlabelled loads.** Unmatched steps are clustered online by log-wattage and typical run length. After five similar occurrences, the clip creates a new number and shows it flashing. In HUNT mode it sounds while that load runs; the household switches things off until the sound stops, then applies the sticker. The sound is the error signal and the person closes the loop. Ordinary daily boils are recognised automatically and used to refine small-load wattages. If two loads cannot be separated by wattage or run length, the display shows a joint cost, such as "2+5", instead of guessing.

**5. Reading waste from correction effort.** For each number, the reference r_k is the median daily cost over the first 14 days. A daily trim follows the actual cost c_k:

u_k ← u_k + 0.15·(c_k − r_k − u_k)

The trim u_k is the extra money per day needed to keep the model true, and it is displayed directly. In fusion terms, rising heating power needed to hold the same temperature reveals worsening confinement. The clip beeps the appliance's number when u_k stays above 15% of r_k for three days. A sudden 40% rise crosses that line on day three, so the alert comes on about day five.

Thermostatic appliances give a further clue from quiet-hours cycles (23:00–05:00). Shorter off-times suggest heat leakage, such as a worn fridge seal, poor tank insulation or a dripping hot tap. Longer on-times with unchanged off-times suggest weak cooling, such as dusty coils. Fridge references are scaled by (T_room − 4)/(T_ref − 4), in °C, using the clip's temperature sensor. For user-controlled loads, the clip shows extra hours, not a fault. Any load running 1.5 times longer than its longest learned run triggers a "left on" beep.

**6. Hardware.** The clip uses a shrouded phototransistor sampled at 200 Hz, a low-power microcontroller with LCD driver and 32 kHz crystal, a segment display, a piezo beeper, three buttons and two AA cells. At a 60 µA average budget, 2,500 mAh gives over three years after self-discharge. For outdoor meters, a two-piece version adds a 433 MHz link to an indoor display.

**7. No-hardware version.** With a basic phone, a caller rings a toll-free voice line during a boil and presses a key at the first and tenth flash of each window while a helper switches appliances. At 2,200 W, ten intervals take 16.4 s; a 0.1 s timing error per press gives about 19 W uncertainty. The line speaks each appliance's cost per hour. This version identifies costs but does not monitor continuously.

## Physics & Logical Feasibility
Timing error is approximately √2·P·δ/T. At 2,200 W, with δ = 20 ms and T = 10 s, this is about 6 W. Voltage is the larger limit: resistive power follows voltage squared, so a 0.5% change shifts a 2 kW kettle by about 20 W. The three-window test cancels steady drift but not sudden dips, so the estimated practical floor is about 40 W, improving with repeats. Smaller loads stay in row 0.

The design assumes a visible, energy-proportional LED with reasonably even pulses. Jitter is a recognised issue ([US10107842](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10107842)); the clip checks regularity during each boil and extends its windows if needed. The bias load must be steady: kettles qualify, while thermostatically cycling irons do not.

## Implementation Readiness & Key Constraints
All components are commodity parts. An estimated roadmap is:

- **Months 0–4:** firmware, and bench tests across common prepaid meter models.
- **Months 4–10:** a 200-home trial with plug-in meters as ground truth.
- **Months 10–18:** tooling and a 10,000-home pilot.
- **Months 18–24:** open manufacturing files and volume production.

Estimated development cost is $3–5 million, well below the $50 million ceiling. The main dependencies are pulse behaviour across meter models, voltage stability on weak networks and optical shielding in sunlight. Release targets should be at least 85% of energy assigned to the correct number or honestly placed in row 0, and fewer than one false waste alert per home per quarter. Homes with only an indoor keypad and an inaccessible outdoor meter are not served by the primary version.

## Utility & Purpose
The clip replaces repeated meter-checking and guessing with one glance: "3: $1.50 today." At an illustrative $0.20/kWh, a 3 kW water heater running 2.5 hours costs $1.50 a day, while a 100 W fridge running 40% of the time costs about $0.19. That comparison shows immediately where to act.

Beneficiaries include renters, people with limited literacy, offline households and families sharing one meter. The brief's 100 million households losing 30 seconds daily would total about 833,000 hours a day; this is an assumption, not a measured figure. The design aims to remove the need for routine checking, though low credit still has to be topped up.

## Potential Applications & Impact
Utilities could include clips with new prepaid connections. Charities and energy advisers could lend them or use the phone version during home visits. Landlords could spot failing water heaters, and repairers could verify a fridge before and after a fix. The same method suits small shops, clinics and solar mini-grids with pulse-output meters.

More broadly, the diagnostic boil is an enabling technique for unsupervised learning from slow, quantised sensors: briefly add a harmless known load so that small hidden changes become visible sooner. Pulse-output gas or water meters may benefit from a similar steady background flow where that flow is useful anyway. Numbering objects instead of naming clusters could also simplify other label-free sensing systems.

## Market/Adoption Feasibility (If Applicable)
Estimated component cost at volume is $3–4, or about $7 delivered; the radio version adds about $2. If a home using 200 kWh a month at $0.20 saves 5%, it saves $2 monthly and recovers the cost in about 3.5 months. That saving is an assumption for the pilot to test. Distribution can use existing token vendors, who already meet customers at the moment credit matters. A picture card replaces a manual. The barriers are trust, meter access and upfront cost, which vendors could spread over several token purchases. The phone version needs no purchase, only a sponsored call of roughly five minutes.

## Risk & Counterarguments
Similar wattages can be confused, and variable-speed appliances do not produce clean steps; joint costs and row 0 expose this uncertainty but do not remove it. An appliance already faulty at setup becomes its own reference, so the card should list typical daily costs for comparison. Running a kettle with other heavy loads may trip a low-limit supply; a smaller 1 kW resistive load can substitute. Medical equipment must never be switched off for testing. The clip must not open, obstruct or resemble tampering with the meter, so utility approval is advisable. Usage patterns reveal occupancy, so data stays on the device.

## Open Questions & Future Research Directions
- How much does pulse jitter vary across widely installed prepaid meters?
- What wattage floor is achievable on weak rural networks, and how many toggles does it require?
- Can the kettle's own measured power serve as a voltage reference to correct other resistive loads?
- Can off-time and on-time shifts reliably separate leaking seals from failing compressors in ordinary homes?
- Could credit-digit changes on an indoor keypad replace the LED during a boil, serving homes with remote meters?
- How should inverter fridges and air conditioners be represented without on/off steps?
- How should stepped tariffs be shared fairly between appliances?

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis that inverts accepted measurement practice. The closest prior art is [optical-sensor load monitoring](https://www.researchgate.net/publication/4078327_Nonintrusive_appliance_load_monitoring_based_on_an_optical_sensor) from LED blinks, together with [on/off subtraction](https://saifullah.ai/work/brojilo/) by flash timing. LED sensing, clustering and feedback estimation are not claimed as new individually.

New relative to those sources is deliberately running a steady household load to accelerate meter pulses, so small appliances can be enrolled while the home stays on. This is combined with machine-issued numbers placed on appliances, and waste read as the ledger's money-valued correction. The searches found no disclosure of the bias step, but they covered excerpts only and do not amount to a full patentability search.

## References & Prior Art Checks
- [Optical-sensor NILM](https://www.researchgate.net/publication/4078327_Nonintrusive_appliance_load_monitoring_based_on_an_optical_sensor)
- [Zhao et al., 2020](https://strathprints.strath.ac.uk/72013/1/Zhao_etal_AE_2020_Non_intrusive_load_disaggregation_solutions.pdf)
- [US9190844B2](https://patents.google.com/patent/US9190844B2/en), load-profile clustering
- [US10460274B2](https://patents.google.com/patent/US10460274B2/en?oq=10%2C460%2C274), on/off pairing
- [US10107842](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10107842), low-jitter pulse output
- Recalled: Hart, "Nonintrusive Appliance Load Monitoring," *Proceedings of the IEEE*, 1992

**Prior art searched:** three searches, reviewed from result excerpts.

1. Query: "measure appliance power by timing electricity meter LED pulse flashes with large steady background load (kettle or heater on) to increase pulse rate and resolve small appliances". Used: [REUK](http://www.reuk.co.uk/wordpress/solar/flashing-led-on-electricity-meter/), [Bluegrays](https://bluegrays.com/en/blog/esp32-read-electricity-meter), [Brojilo](https://saifullah.ai/work/brojilo/), US10107842.
2. Query: "non-intrusive load monitoring from meter LED pulse optical sensor appliance disaggregation unsupervised prepaid meter patent low-cost household cost per appliance". Used: optical-sensor NILM, Zhao et al.
3. Query: "patent energy disaggregation pulse output meter deliberately operating high-power resistive load as bias to shorten pulse interval, detect small appliance on/off step, unlabelled cluster number sticker on appliance, audible indication". Used: US9190844B2, US10460274B2.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/kettle-boil-meter-clip-that-numbers-each-appliance-and-shows-what-it-costs-on-prepaid-power)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-kettle-boil-meter-clip-that-numbers-each-appliance-and-shows-what-it-costs-on-prepaid-power)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-kettle-boil-meter-clip-that-numbers-each-appliance-and-shows-what-it-costs-on-prepaid-power)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Kettle-Boil-Meter-Clip-That-Numbers-Each-Appliance-and-Shows-What-It-Costs-on-Prepaid-Power.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Kettle-Boil-Meter-Clip-That-Numbers-Each-Appliance-and-Shows-What-It-C.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Kettle-Boil-Meter-Clip-That-Numbers-Each-Appliance-and-Shows-What-It.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/Os_53nJYqJkPRf1rfqp84bPW26fhUunHSNy7d9TWgHM)
- [View Implementation Guide on Arweave](https://arweave.net/NzJbXuPkH9fkgXtk0BSUrL8BkvGxbT5GsLQrYnJwjzw)

**Suggested Citation:**
> Unpatentable.org (2026). *Kettle-Boil Meter Clip That Numbers Each Appliance and Shows What It Costs on Prepaid Power.* Defensive Publication Series.
> https://unpatentable.org/innovation/kettle-boil-meter-clip-that-numbers-each-appliance-and-shows-what-it-costs-on-prepaid-power

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Unsupervised Learning",
  "published": "2026-12-30",
  "arweave_main_tx": "Os_53nJYqJkPRf1rfqp84bPW26fhUunHSNy7d9TWgHM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "NzJbXuPkH9fkgXtk0BSUrL8BkvGxbT5GsLQrYnJwjzw",
  "value_unlocked": "$0.92B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
