# Schottky diode component research

User-supplied component research record. Distributor identifiers and availability below were checked on 2026-12-04; recheck before ordering. These are candidate references and preferences, not circuit approvals or a BOM selection.

## Vishay BAT54 family preference

**Source:** [Vishay BAT54, BAT54A, BAT54C, BAT54S datasheet](https://www.vishay.com/docs/86410/bat54_bat54a_bat54c_bat54s.pdf), Rev. 1.1, 2024-02-21.

Prefer the Vishay BAT54 family where a BAT54-series Schottky diode is suitable. The physical package is **SOT-23**, not SOT-22. Use KiCad's standard diode symbols and the `Package_TO_SOT_SMD:SOT-23` footprint for all four variants. For the single BAT54, use `Diode:D_Schottky` and set Value to `BAT54`; the standard library has exact `Diode:BAT54A`, `Diode:BAT54C`, and `Diode:BAT54S` symbols.

| Vishay type | Circuit | KiCad symbol | Example orderable part numbers |
|---|---|---|---|
| BAT54 | Single Schottky diode | `Diode:D_Schottky` (Value: `BAT54`) | `BAT54-E3-08`, `BAT54-E3-18` |
| BAT54A | Dual, common anode | `Diode:BAT54A` | `BAT54A-E3-08`, `BAT54A-E3-18` |
| BAT54C | Dual, common cathode | `Diode:BAT54C` | `BAT54C-E3-08`, `BAT54C-E3-18` |
| BAT54S | Dual, series connected | `Diode:BAT54S` | `BAT54S-E3-08`, `BAT54S-E3-18` |

The `-E3` variants are RoHS-compliant commercial-grade parts. `-08` and `-18` indicate Vishay's 7-inch and 13-inch reel options. The datasheet also lists `-HE3_A` AEC-Q101-qualified variants; select the exact order code required by the supplier. Device marking codes: L8 (BAT54), L46 (BAT54A), L47 (BAT54C), and L48 (BAT54S).

### UK distributor identifiers

These are listings for Vishay `-E3-08` variants, checked 2026-12-04. DigiKey suffixes identify packaging: `CT-ND` is cut tape, `TR-ND` is tape and reel, and `DKR-ND` is Digi-Reel.

| Vishay MPN | Farnell order code | RS stock number | DigiKey cut-tape number |
|---|---|---|---|
| BAT54-E3-08 | [2433349](https://uk.farnell.com/vishay/bat54-e3-08/diode-schottky-30v-sot-23/dp/2433349) | No matching Vishay single BAT54 listing located | [BAT54-E3-08CT-ND](https://www.digikey.co.uk/en/products/detail/vishay-general-semiconductor-diodes-division/BAT54-E3-08/3104424) |
| BAT54A-E3-08 | [3774991](https://uk.farnell.com/vishay/bat54a-e3-08/schottky-diode-common-anode-40v/dp/3774991) | [177-7621](https://uk.rs-online.com/web/p/rectifier-diodes-schottky-diodes/1777621/) | [BAT54A-E3-08CT-ND](https://www.digikey.co.uk/en/products/detail/vishay-general-semiconductor-diodes-division/BAT54A-E3-08/3104178) |
| BAT54C-E3-08 | [2689979](https://uk.farnell.com/vishay/bat54c-e3-08/diode-schottky-30v-0-2a-sot-23/dp/2689979) | [903-0710](https://uk.rs-online.com/web/p/schottky-diodes-rectifiers/9030710) | [BAT54C-E3-08CT-ND](https://www.digikey.co.uk/en/products/detail/vishay-general-semiconductor-diodes-division/BAT54C-E3-08/1125418) |
| BAT54S-E3-08 | [1612328](https://uk.farnell.com/vishay/bat54s-e3-08/diode-schottky-0-2a-30v-sot-23/dp/1612328) | [815-1229](https://uk.rs-online.com/web/p/schottky-diodes-rectifiers/8151229) (100-piece pack) | [BAT54S-E3-08CT-ND](https://www.digikey.co.uk/en/products/detail/vishay-general-semiconductor-diodes-division/BAT54S-E3-08/3104423) |

**BAT54A listing discrepancy:** Farnell order code 3774991 was described as 40 V, while Vishay's family datasheet specifies 30 V for BAT54A. The MPN matches, but confirm the exact part and rating with Farnell before ordering.

## Higher-current single Schottky options

These were evaluated as single-diode candidates above the BAT54's 200 mA rating. SDM20U40-7 is a small step up at 250 mA; SS14 is rated 1 A in a larger SMA (DO-214AC) package. Current ratings depend on datasheet mounting and thermal conditions.

| Manufacturer part number | Ratings | Package | Farnell | RS | DigiKey cut-tape number |
|---|---|---|---|---|---|
| SDM20U40-7 (Diodes Incorporated) | 40 V, 250 mA; max VF 0.60 V at 200 mA; 190 mW | SOD-523 | [3127447](https://uk.farnell.com/diodes-inc/sdm20u40-7/diode-schottky-single-40v-sod/dp/3127447) | No matching listing located | [SDM20U40-7DICT-ND](https://www.digikey.co.uk/en/products/detail/diodes-incorporated/SDM20U40-7/583773) |
| SS14-E3/61T (Vishay) | 40 V, 1 A average forward rectified current | SMA (DO-214AC) | [9551280](https://uk.farnell.com/vishay/ss14-e3-61t/diode-schottky-1a-40v-do-214ac/dp/9551280) | [638-7915](https://uk.rs-online.com/web/p/schottky-diodes-rectifiers/6387915) | [SS14-E3/61TGICT-ND](https://www.digikey.co.uk/en/products/detail/vishay-general-semiconductor-diodes-division/SS14-E3-61T/1091538) |

For KiCad, use `Diode:D_Schottky` for both. Assign `Diode_SMD:D_SOD-523` to SDM20U40-7 and `Diode_SMD:D_SMA` to SS14. SS14 is the higher-current option here; neither diode replaces a battery charge controller.

## 5 A Schottky option

| Manufacturer part number | Ratings | Package | Farnell | RS | DigiKey cut-tape number |
|---|---|---|---|---|---|
| Vishay SSC54-E3/57T | 40 V; 5 A average forward rectified current; max VF 0.49 V at 5 A | SMC (DO-214AB) | [2889250](https://uk.farnell.com/vishay/ssc54-e3-57t/schottky-rect-single-40v-do-214ab/dp/2889250) | [919-0720](https://uk.rs-online.com/web/p/schottky-diodes-rectifiers/7103812) | [SSC54-E3/57TGICT-ND](https://www.digikey.co.uk/en/products/detail/vishay-general-semiconductor-diodes-division/SSC54-E3-57T/1091694) |

In KiCad, use `Diode:D_Schottky` with `Diode_SMD:D_SMC`. Vishay's 5 A rating is specified at lead temperature, and its thermal characteristics are based on an aluminium substrate. At the maximum specified forward drop, dissipation is approximately 2.45 W (`5 A × 0.49 V`), so the PCB must provide the required heat spreading. Do not treat 5 A as an unconditional current rating for any PCB.

## Other Schottky parts used on the Adeept PCB

These are references for common 3 A SMC and 5 A SMC/axial diode options. `SK54` is a generic designation used by multiple manufacturers; choose and record a specific manufacturer's part when ordering. The Microchip 1N5824 is 30 V, not 40 V. Other vendors may publish different ratings under the same generic number, so do not assume all 1N5824 parts are interchangeable.

| Manufacturer part number | Ratings | Package | Farnell | RS | DigiKey |
|---|---|---|---|---|---|
| Vishay SS34-E3/57T | 40 V; 3 A average forward current; max VF 0.50 V at 3 A | SMC (DO-214AB) | [2101196](https://uk.farnell.com/vishay/ss34-e3-57t/diode-rectifier-3a-40v-do-214ab/dp/2101196) | No matching Vishay listing located | [SS34-E3/57TGICT-ND](https://www.digikey.co.uk/en/products/detail/vishay-general-semiconductor-diodes-division/SS34-E3-57T/1091554) |
| Good-Ark SK54 | 40 V; 5 A average forward current; max VF 0.55 V at 5 A | SMC (DO-214AB) | No listing located | No listing located | [4786-SK54CT-ND](https://www.digikey.co.uk/en/products/detail/good-ark-semiconductor/SK54/18649080) |
| Microchip 1N5824 | 30 V; 5 A average forward current; max VF 0.37 V at 5 A | Axial, DO-201AD | No listing located | No listing located | [1N5824-ND](https://www.digikey.co.uk/en/products/detail/microchip-technology/1N5824/5401166) (discontinued) |

Use `Diode:D_Schottky` for all three. Assign `Diode_SMD:D_SMC` to SS34 and SK54. For axial 1N5824 use `Diode_THT:D_DO-201AD_P15.24mm_Horizontal`. DigiKey currently lists 1N5824 as discontinued; for a new design, choose an active 30 V/5 A axial part with a verified datasheet.

## BAT54 datasheet limits and pinout caution

| Datasheet limit at 25 °C | Value | Design note |
|---|---:|---|
| Repetitive peak reverse voltage, VRRM | 30 V | Applies to each diode junction. |
| Forward continuous current, IF | 200 mA | Datasheet footnote specifies an infinite heatsink; not a general board-level operating guarantee. |
| Repetitive peak forward current, IFRM | 300 mA | Repetitive peak rating, not the non-repetitive surge rating. |
| Surge forward current, IFSM | 600 mA | Pulse duration less than 1 s. |
| Total power dissipation, Ptot | 230 mW | On FR-4 with Vishay's recommended solder footprint; derate with ambient temperature. |

Check the exact package pin diagram in the datasheet when wiring single and dual variants. SOT-23 pin assignments differ by circuit configuration; do not infer pinout from the shared package alone.

## References

- [Vishay BAT54, BAT54A, BAT54C, BAT54S datasheet](https://www.vishay.com/docs/86410/bat54_bat54a_bat54s.pdf), Rev. 1.1, 2024-02-21.
- [Diodes Incorporated SDM20U40 datasheet](https://www.diodes.com/datasheet/download/SDM20U40.pdf), Rev. 12-2, 2023-05.
- [Vishay SS12 to SS16 datasheet](https://www.vishay.com/docs/88746/ss12.pdf), Document 88746, 2020-04-23.
- [Vishay SSC53L and SSC54 datasheet](https://www.vishay.com/docs/88885/ssc53l.pdf), Document 88885, 2020-04-23.
- [Good-Ark SK54 listing and datasheet link](https://www.digikey.co.uk/en/products/detail/good-ark-semiconductor/SK54/18649080).
- [Microchip 1N5824 product page and datasheet](https://www.microchip.com/en-us/product/1n5824-rectifier).
- [KiCad Diode symbol library](https://github.com/KiCad/kicad-symbols/blob/master/Diode.kicad_sym).
- [KiCad Package_TO_SOT_SMD footprint library](https://github.com/KiCad/kicad-footprints/tree/master/Package_TO_SOT_SMD.pretty).
- [KiCad Diode_SMD footprint library](https://github.com/KiCad/kicad-footprints/tree/master/Diode_SMD.pretty).
