# Datasheets

Vendor datasheets are not stored in this repository. Links to the main parts are listed below.

## Protection sheet (`hardware/sheets/protection.kicad_sch`)

| Ref | Part | Manufacturer | Datasheet |
|---|---|---|---|
| U101 | TPS12120QRGERQ1 (high-side switch controller) | Texas Instruments | [tps1212-q1.pdf](https://www.ti.com/lit/ds/symlink/tps1212-q1.pdf) |
| Q101 | IAUAN04S7N004AUMA1 (main FET, 40 V) | Infineon | [datasheet](https://www.infineon.com/assets/row/public/documents/10/49/infineon-iauan04s7n004-datasheet-cn.pdf) |
| Q103 | BUK7Y12-40EX (precharge FET) | Nexperia | [BUK7Y12-40E.pdf](https://assets.nexperia.com/documents/data-sheet/BUK7Y12-40E.pdf) |
| R103 | PEWM1216FL500K9 (0.5 mΩ shunt) | RESI | — |
| R115 | CRCW25121R00FKEGHP (1 Ω pulse-proof) | Vishay Dale | [crcwhpe3.pdf](https://www.vishay.com/docs/20043/crcwhpe3.pdf) |
| RT101 | NCU18XH103F6SRB (10 k NTC) | Murata | [L0770E.pdf](https://www.murata.com/en-us/products/productdata/8796836233246/L0770E.pdf) |
| SW101 | EG1215AA (storage switch, SMT right-angle SPDT, 25 mA @ 24 VDC, not AEC) | E-Switch | [EG1215.pdf](https://configured-product-images.s3.amazonaws.com/Datasheets/EG1215.pdf) |
| D101, D104 | SZ1SMC22AT3G / SZ1SMC24AT3G (TVS) | Littelfuse | [SZ1SMCxxA](https://www.littelfuse.com/media?resourcetype=datasheets&itemid=EF14A087-3CB0-42B5-9558-C6C6434E3449&filename=Littelfuse-TVS-Diode-SZ1SMCxxA-Datasheet) |
| D102 | SS10P4HM3_A/H (Schottky) | Vishay | [ss10p4.pdf](https://www.vishay.com/docs/88983/ss10p4.pdf) |
| D103 | SZBZX84C15LT1G (15 V zener) | onsemi | [bzx84c2v4lt1-d.pdf](https://www.onsemi.com/pdf/datasheet/bzx84c2v4lt1-d.pdf) |
| D105 | SBAS16LT1G | onsemi | [bas16lt1-d.pdf](https://www.onsemi.com/pdf/datasheet/bas16lt1-d.pdf) |
| D108 | SML-D12P8WT86C (green LED) | Rohm | [datasheet](https://www.rohm.com/datasheet?p=SML-D12P8W(C)) |
| Q104 | SBC857BLT1G | onsemi | [bc856alt1-d.pdf](https://www.onsemi.com/pdf/datasheet/bc856alt1-d.pdf) |
| Q105 | SBC847BLT1G | onsemi | [bc846alt1-d.pdf](https://www.onsemi.com/pdf/datasheet/bc846alt1-d.pdf) |

## USB-PD sheet (`hardware/sheets/usb_pd.kicad_sch`)

| Ref | Part | Manufacturer | Datasheet |
|---|---|---|---|
| U201 | MPQ4242BGVE-0000-AEC1 (USB PD buck-boost) | MPS | [product page](https://www.monolithicpower.com/en/mpq4242b-aec1.html) |
| Q201 | NVTFS5C658NLTAG (high-side FET, 60 V 5.0 mΩ, AEC-Q101) | onsemi | [nvtfs5c658nl-d.pdf](https://www.onsemi.com/download/data-sheet/pdf/nvtfs5c658nl-d.pdf) |
| L201 | CSBX1275-4R7M (4.7 µH, Isat 30 A, AEC-Q200) | Codaca | [CSBX1275.pdf](https://www.codaca.com/Private/Pdf/CSBX1275.pdf) |
| U202 | TPD4E05U06QDQARQ1 (USB ESD, AEC-Q101) | Texas Instruments | [tpd4e05u06-q1.pdf](https://www.ti.com/lit/ds/symlink/tpd4e05u06-q1.pdf) |
| TH201 | NCU18WF104F6SRB (100 k NTC, B 4250 K, AEC-Q200) | Murata | [NCU18 6SRB spec](https://pim.murata.com/asset/pim4/ntcForTemperatureSensor/SPEC_NCU18S-150_PDF_NTCFORTEMPERATURESENSOR) |
| J201 | UJ20-C-H-G-SMT-1-P16-TR (USB-C receptacle) | Same Sky | [uj20-c-h-g-smt-1-p16-tr.pdf](https://www.sameskydevices.com/product/resource/uj20-c-h-g-smt-1-p16-tr.pdf) |

## 5V buck sheet (`hardware/sheets/5v5a.kicad_sch`)

| Ref | Part | Manufacturer | Datasheet |
|---|---|---|---|
| U301 | AP64500QSP-13 (5 A synchronous buck, AEC-Q100) | Diodes Incorporated | [AP64500Q.pdf](https://www.diodes.com/assets/Datasheets/AP64500Q.pdf) |
| L302 | 744393605220 (22 µH, WE-XHMI 1010, AEC-Q200) | Würth Elektronik | [744393605220.pdf](https://www.we-online.com/components/products/datasheet/744393605220.pdf) |
| L301 | TFM201210ALMAR33MTAA (330 nH input filter) | TDK | — |
| TP301, TP303 | RCU-0C (test point) | TE Connectivity | — |
| D301 | SML-D12P8WT86C (green LED, 5 V present) | Rohm | [datasheet](https://www.rohm.com/datasheet?p=SML-D12P8W(C)) |
| J301 | XT30PW-F (5 V output, 15 A) | Changzhou Amass Elec | [XT30PW-F spec](https://datasheet.lcsc.com/datasheet/pdf/8e4f5fbe132d96575dda54e56e670896.pdf) |

## Root sheet

| Ref | Part | Manufacturer | Datasheet |
|---|---|---|---|
| J1, J2 | Makita LXT battery blade terminal (custom, 1 x 20 x 30 mm, 4 tabs; footprint Makita_LXT_Battery_Terminal) | — | — |
| J3, J4 | XT30PW-F (output to ODrives, 15 A) | Changzhou Amass Elec | [XT30PW-F spec](https://datasheet.lcsc.com/datasheet/pdf/8e4f5fbe132d96575dda54e56e670896.pdf) |
