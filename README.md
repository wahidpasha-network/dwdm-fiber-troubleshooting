<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:450A0A,100:DC2626&height=190&section=header&text=DWDM%20Fiber%20Troubleshooting&fontSize=40&fontColor=ffffff&desc=Live%20Huawei%20DWDM%20%7C%20Long-Distance%20End-to-End%20Fiber&descSize=19&descAlignY=66&animation=fadeIn" width="100%"/>
</div>

# 📡 End-to-End Fiber Troubleshooting — Live Huawei DWDM

By **Wahid Pasha**, Network Engineer, Riyadh, Saudi Arabia.  
Technical notes on isolating and restoring faults on long-distance DWDM transport links. No client data, live network details or confidential configurations are included.

> ⚠️ **Live network rule:** On a live DWDM link, never disconnect traffic fibers to "test". Measure from monitor ports, use in-service wavelengths (1625/1650 nm) for OTDR where approved, and follow the change/permit process of the operator.

---

## 1. Huawei DWDM System Overview

Typical Huawei transport platforms: **OptiX OSN 8800 / OSN 9800**, managed through **U2000 / NCE**.

| Building Block | Function |
|---|---|
| **OTU** (Optical Transponder Unit) | Converts client signal (SDH/Ethernet) to a specific DWDM wavelength |
| **MUX / DEMUX** (e.g. M40 / D40) | Combines / separates up to 40 wavelengths |
| **OA** — Optical Amplifier (OBU / OAU / OPU) | Boosts optical power per span (EDFA) |
| **FIU** (Fiber Interface Unit) | Connects line fiber; separates OSC and main optical path |
| **OSC** (Optical Supervisory Channel) | Management/communication channel between sites, independent of traffic |
| **OLP** (Optical Line Protection) | Automatic switching to protection fiber route on failure |

Signal path (simplified):  
`Client → OTU → MUX → OA (booster) → FIU → Line Fiber → ... spans with OA ... → FIU → OA (pre-amp) → DEMUX → OTU → Client`

---

## 2. Key Parameters to Check

| Parameter | Meaning | Problem Indication |
|---|---|---|
| **Span loss** | Loss of one fiber span between amplifiers/sites | Higher than design = fiber degradation, bend, bad splice, dirty connector |
| **Input / output power (OA)** | Amplifier power levels | Low input = upstream span problem; check gain and total output |
| **Channel power** | Power per wavelength (via OSA / board monitoring) | One channel low = OTU/laser issue; all channels low = common path |
| **OSNR** | Optical signal-to-noise ratio | Low OSNR → BER increase, FEC corrections, errors |
| **BER / FEC** | Bit errors before/after forward error correction | Rising pre-FEC BER = optical quality degrading |
| **OSC status** | Supervisory channel between sites | OSC down with traffic down = likely fiber cut on that span |

---

## 3. End-to-End Troubleshooting Flow

### Step 1 — Understand the alarm (NMS first)
- Check NCE/U2000 alarms: which site, which board, which direction, start time
- Is it **one channel**, **all channels on one span**, or **complete site isolation**?
- Check protection status: did OLP switch to protection route? Is traffic running on protection?

### Step 2 — Isolate the section
- **One wavelength affected** → check OTU board, laser power, client side, patch cord at that site
- **All wavelengths, one direction** → check OA, FIU, line fiber in that direction
- **Both directions + OSC down** → high probability of **fiber cut** on that span
- Compare power levels site by site from transmit end to receive end to find where power drops

### Step 3 — Check optical powers (monitor ports only)
- OA input/output power at each site vs commissioning values
- **OSA** at monitor port: channel powers, OSNR, tilt, missing channels
- A sudden extra loss (e.g. several dB) on one span points to fiber/connector degradation in that span

### Step 4 — Inspect and clean connectors
- Inspect patch cords and ODF connectors with fiber microscope (IEC 61300-3-35 pass/fail)
- Clean and re-inspect before reconnecting — dirty connectors are a common cause of high loss and reflectance

### Step 5 — OTDR fault location
- For dark/protection fiber: OTDR at 1310/1550 nm with launch fiber
- For live fiber (only if approved and filtered): in-service **1625/1650 nm** OTDR
- Test from **both ends** where possible; correlate event distance with route map / splice closures / manholes
- Identify: break point, high-loss splice, bend, or connector event

### Step 6 — Field restoration
- Coordinate with fiber field team: exact distance, route, closure/manhole location
- Temporary restoration (spare fiber / protection route) first, permanent repair after
- After splicing: OTDR verification, splice loss within target, LSPM end-to-end loss

### Step 7 — Verify service recovery
- Alarms cleared on NMS, OSC restored
- Channel powers and OSNR back to normal range
- BER/FEC stable, no error seconds
- Protection returned to normal working route as per operator procedure
- Update ticket with root cause, location, loss values and test reports

---

## 4. Common Fault Scenarios

| Symptom | Likely Cause | First Check |
|---|---|---|
| All channels down + OSC down, one span | Fiber cut | OA input power = no light; OTDR distance to break |
| Gradual power drop over days | Fiber bend, water ingress, degrading splice | Span loss trend, OTDR event comparison with old trace |
| One channel errors, others normal | OTU laser degradation / dirty connector | Channel power on OSA, OTU board alarms |
| OSNR low, BER rising | Amplifier issue, high span loss, too many spans | OA gain/output, span loss, OSA noise floor |
| High reflectance alarms | Dirty/damaged connector, open connector | Microscope inspection, OTDR reflective event |
| Protection switched, traffic OK | Working route failure | Troubleshoot working route; do not disturb protection |

---

## 5. Documentation After Every Fault
- Date/time, affected span and direction, alarms observed
- Power/OSNR values before and after
- OTDR traces (.SOR), inspection images, OSA screenshots
- Fault distance and physical location, root cause, repair action
- Final span loss and service verification result

## Author
**Wahid Pasha** — Network Engineer, Riyadh, Saudi Arabia  
GitHub: [@wahidpasha-network](https://github.com/wahidpasha-network)
