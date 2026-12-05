---
aliases:
  - PURSUE
  - PURSUE Task Force
  - Presidential Unsealing and Reporting System for UAP Encounters
  - Presidential Unsealing and Reporting System for Unidentified Anomalous Phenomena Encounters
category: "U.S. Government"
tags:
  - Organization
  - UAP
  - USGovernment
  - TaskForce
  - Declassification
  - Records
  - Disclosure
summary: "Presidential task force created to review and declassify UAP information, implemented in July 2026 by a Principal Deputy DNI memorandum waiving prior NDAs for disclosures to AARO or PURSUE designees."
relations:
  - type: partner_of
    with: "[[All-domain Anomaly Resolution Office]]"
    start: 2026-07-31
    role: "the PDNI implementation memorandum directs workforce reporting of all UAP information 'to AARO, or to an authorized PURSUE representative'"
    fn: 1
created: 2026-12-04
updated: 2026-12-04
---

The Presidential Unsealing and Reporting System for UAP Encounters (PURSUE) is a Presidential task force charged with review and declassification of [[Unidentified Anomalous Phenomena|UAP]] information. Its implementation mechanism first surfaced in a memorandum from the Principal Deputy Director of National Intelligence dated July 31, 2026, posted on the House Oversight Committee member [[Eric Burlison]]'s congressional website.

### Implementation guidance

Memorandum ES2026-00818, signed by Principal Deputy Director of National Intelligence [[Aaron Lukas]] on July 31, 2026, provides "preliminary guidance for the release of all Unidentified Anomalous Phenomena (UAP) information to the Presidential Unsealing and Reporting System for UAP Encounters (PURSUE) Task Force for review and declassification." It states that "Consistent with Presidential Direction, the Department of War (DoW) and the government employees and contractors with relevant information on UAPs shall have prior non-disclosure agreements (NDA), agreements, oaths, or commitments waived when speaking with authorized government representatives of the [[All-domain Anomaly Resolution Office]] (AARO) or PURSUE."[^1]

The memorandum directs every Intelligence Community element to coordinate with the Office of the Director of National Intelligence within 30 days of receipt to establish a PURSUE designee and inform its workforce of the President's order, and to ensure the workforce knows that "any previous or existing NDAs prohibiting disclosure to the President, or designees like PURSUE, are no longer in force" and that anyone with knowledge of UAP information should report it to AARO or an authorized PURSUE representative.[^1]

Distribution was to the Directors of the CIA, DIA, NGA, NRO, NSA and FBI; the Under Secretaries for Intelligence and Security at the Department of War and DHS; the Assistant Secretaries for Intelligence at State and Treasury; the DEA Chief of Intelligence; the Department of Energy Office of Intelligence and Counterintelligence; and the intelligence chiefs of the Army, Navy, Marine Corps, Air Force, Space Force and Coast Guard.[^1]

### Relation to the UAP Disclosure Act

Representative Burlison announced on July 22, 2026 that the House had adopted his [[Unidentified Anomalous Phenomena Disclosure Act|UAP Disclosure Act]] as an amendment to the fiscal 2027 defense bill. His release states that the measure would create a permanent records collection at the National Archives, "establish an independent UAP Records Review Board," extend disclosure requirements to covered government contractors, and "would support President Trump's Presidential Unsealing and Reporting System for UAP Encounters (PURSUE)."[^2]

### Published Tranches

Between May 8 and November 20, 2026 the Department of War published eight PURSUE tranches on war.gov/UFO, totaling 394 records: Release 01 on May 8 (31 records: case files, photographs, mission reports, cables and crew debriefings), Release 02 on May 22 (64 records, mostly video evidence and seven audio recordings including the Apollo 12 and Apollo 17 mission audio), Release 03 on June 12 (72 records), Release 04 on July 10 (40 records, including the 1948 [[Project Sign]] progress report), Release 05 on August 7 (41 records, including the November 1963 diplomatic cables on the Bahia, Brazil crash), Release 06 on September 18 (75 records, including the AAWSAP statement of objectives, contract modification and two DIRD reports on biomaterials and field effects on human biological tissues), Release 07 on October 23 (28 records, including the [[Bigelow Aerospace Advanced Space Studies|BAASS]] monthly reports, Project Management Plan, Utah Ranch investigation report and the AARO triangular-craft witness debrief), and Release 08 on November 20 (43 records, including the BAASS Ten Month Report and the complete 2008-2010 DIA-AAWSAP correspondence chain from solicitation through the denied Special Access Program request).[^3][^4]

### Released Document Series

Release 06 carries the Defense Intelligence Agency's FY2009 "Acquisition Threat Support" series of Advanced Aerospace Weapon System Applications (AAWSA) Defense Intelligence Reference Documents, produced by the Defense Warning Office's Acquisition Support Division (DWO-3) under tasking coded DIA-08-0912-006. Authors are redacted as "AAP Person" designators. The series includes "Biomaterials" (DOW-UAP-D119), "Anomalous Acute and Subacute Field Effects on Human Biological Tissues" (DOW-UAP-D128, whose author footnote states he "once ran the INSCOM effort" as the Assistant National Intelligence Officer for Science and Technology and chaired a DIA-sponsored National Academy of Sciences update study on military neuroscience), "Technological Approaches to Controlling External Devices" (DOW-UAP-D130), and the exotic-propulsion volumes DOW-UAP-D131 through D153 covering superconductors and gravity, vacuum spacetime-metric engineering, antigravity, traversable wormholes, negative mass, high-frequency gravitational-wave communications, quantum-vacuum energy, biosensors and BioMEMS, and related topics.[^5] Release 07 adds the final BAASS monthly report (DOW-UAP-D173, November 2009), which documents the February 2009 executed purchase order with MUFON and a $10,000 monthly stipend reduction, plus a Utah Ranch status update covering November 16-19, 2009 security-officer events and experiments.[^6]

### Release package forensics

All 220 substantive PDF files across the eight tranches are encrypted with the PDF Standard security handler revision 6, AESV3 256-bit, with an empty user password; a uniform permission mask allows printing, annotation, form filling, text and image extraction and high-resolution printing while denying document modification and assembly.[^7] The files are linearized for web delivery, carry the identical XMP toolkit string `Adobe XMP Core 9.1-c001 79.675d0f7, 2023/06/11`, contain no embedded files and effectively no annotations, and retain document-level `dc:creator`/`dc:title` metadata, indicating a curated packaging manifest rather than raw folder exports.[^7] D167-test.pdf is the only unencrypted file in the corpus, consistent with a pipeline test artifact. The Downloads-folder copies of D172, D173, D191 and USG-D002 are byte-identical to the corpus files, confirming the corpus holds the official war.gov downloads rather than third-party re-saves.[^7]

### Producer clusters and processing sessions

The Producer field separates the corpus into distinct processing batches. `Adobe Acrobat (32-bit) 26 Paper Capture Plug-in` accounts for 178 files, the standard OCR path for paper originals; a `with ClearScan` variant appears on 22 files and clusters almost entirely in Release 08 with XMP modify dates of September to November 2026, suggesting a different review or operator preference late in the cycle. `Adobe Acrobat Pro (64-bit) 24 Paper Capture Plug-in` appears on eight files, D155 through D164, the Air Intelligence Information Report and Flying Object Report series (1953-1957), created July 23 and 28, 2026, weeks before their Release 07/08 posting; Release 08's D189-D205 versions of the same report series went through the 32-bit pipeline instead, so the 64-bit track is a parallel or re-scan line for that series.[^7] Two files were produced directly from Word for 365, bypassing Paper Capture. Font resources corroborate the split: the born-digital files carry Office-era subset fonts (D176 has Cambria and ArialMT subsets; D172 carries `*Arial Black` and `*Calibri-Bold` subsets), while the scanned files sit on top of the same typewriter-era source pages seen in the mirror corpora.[^7]

The `Author` field is manually entered and its errors are diagnostic: `Department of War` appears 119 times, FBI 14, CIA 10, DOW 4, Local Law Enforcement 4, EOP 3, Department of Energy 2 and Department of State 2, alongside the typos `Departmetn of War` (D158) and `Department of WAr` (D159), both inside the 64-bit July batch, indicating a different operator typing metadata on a different machine than the bulk pipeline. Four files carry a bogus `CreationDate` of April 9, 1997, preserved or scrubbed source dates inconsistent with the 2026 processing calendar.[^7] XMP CreationDate clusters otherwise reproduce the tranche schedule: May 2026 for Releases 01-02, June for Release 03, July for Releases 04-05 plus the AIR batch, September for Release 06, and October-November for Releases 07-08.[^7]

### Redaction-marker families

The packages do not apply one uniform redaction treatment; the token scheme differs by source series. The AAWSAP DIRD cluster (D119-D153) uses `AAP Person N` and `MP Person N` author pseudonyms. The AARO witness debrief D176 carries 76 `1843(a)(N)`-style field tokens plus 6 `AAP Person` designators; diffing PURSUE D175 against the leaked unredacted copy resolves `1843(a)(2)` to the Kenneth Arnold position, establishing that the tokens are positional field redactions (name, date, role slots) rather than random placeholders. Modern-era files (D106-D109, USG-D001, D101, D114, DOE-D002, D208, D212) retain literal `(b)(6)` exemption text in the OCR layer, meaning the exemption stamp was part of the source page and was not itself redacted. At least three generations of redaction practice therefore coexist inside a single release series.[^7][^8]

### Declassification authority on the mission reports

D106-D109, the unresolved UAP and mission reports covering Iraq and the Middle East (2022 and 2025), carry declassification banners reading `Declassified by MG Richard A. Harrison, USCENTCOM Chief of Staff` with dates rendered as `20260608` (D106) and `20260710` (D107-D109); D106's stamp shows degraded OCR consistent with a photocopied original.[^7] D107 retains `SECRET//REL TO USA FVEY` and `NOFORN` banners in the scan layer with a `Declassification Date (YYYYMMDD)` field whose OCR reads `20501028`, likely a mis-scanned digit for a 2025 or 2026 event date pending visual verification.[^7] Harrison is verified as CENTCOM Chief of Staff via the centcom.mil biography, in the role since roughly June 2025; the banners indicate USCENTCOM, not AARO, was the declassifying activity for that series.[^9]

### Mirror generations

The same documents exist in at least three distinct PDF generations across mirrors. The official war.gov copies are the AES-256 Acrobat 26 generation described above. The leaked copies on documents2.theblackvault.com carry older toolchains: Tic_Tac_Full_Report1.pdf (the leaked version of D175, the BAASS self-assessment) was produced by `Adobe Acrobat Pro 11.0.0 Paper Capture Plug-in`, created July 27, 2015 and modified July 31, 2025, and the Ten Month Report filename embeds the millisecond epoch 1526682843046 (May 19, 2018) while the PDF itself carries a July 27, 2015 creation date, pointing to a BAASS-era PDF toolchain in use by 2015 and a July 2025 re-touch consistent with the Phenomenon Files leak wave.[^10] The documents3.theblackvault.com mirror is a third generation: nine sampled files are all ABBYY FineReader PDF, unencrypted, created September-October 2026, i.e. post-release third-party re-scans rather than the official originals.[^11] D188 (Review of AAWSAP Contract Deliverables) exists in at least five PDF generations across these mirrors.[^11]

On the DIA side, 56 AAWSAP-related PDFs on the DIA reading room share XMP modify timestamps of April 24 and 28, 2025 between 07:04 and 09:12, roughly 30 seconds per file in alphabetical order, recording one bulk re-save or redaction pass rather than organic per-file edits; the underlying scans date to January 24, 2021 and March 3-4, 2022 via `OmniPage CSDK 18` and `Hewlett-Packard MFP` creators under `Adobe Acrobat Pro 24 Paper Capture`.[^12] TBV-hosted copies show two creation batches on March 25 and 30, 2022 split across `Adobe Acrobat 9.55 Paper Capture` plus `HP MFP` (39 files) and `ABBYY FineReader 15` (6 files).[^11]

### Dataset provenance

The structured dataset behind the tranche index is Flynn Lin's UFO Declassified release: `uap-documents.csv` (394 records, nine fields: slug, title, agency, year, release, location, file_types, evidence_labels, record_url) is byte-identical to the CSV inside `ufo-unclassified-dataset-v1.4.0.zip`, a full export of the GitHub repo `Starmadebydata/ufo-unclassified` at commit c85ff08 released November 25, 2026, including `.zenodo.json`, an editorial calendar, scripts and site assets. Zenodo DOIs 10.5281/zenodo.23854002 (concept) and .23854053 (v1.3.0) are registered to the project, with a Kaggle mirror under user `feifeiai`.[^13]

### Footnotes

[^1]: Principal Deputy Director of National Intelligence Aaron Lukas, "Preliminary Guidance for Implementation of NDA Waiver," memorandum ES2026-00818, July 31, 2026 (2 pp., scanned; text via OCR). Distributed to IC agency heads; copy hosted at burlison.house.gov and captured by the Internet Archive November 1, 2026. https://web.archive.org/web/20261101184339/https://burlison.house.gov/sites/evo-subsites/burlison.house.gov/files/evo-media-document/memorandum_2026.pdf
[^2]: "Rep. Burlison Introduces UAP Disclosure Act 2025 Amendment to NDAA," press release, Representative Eric Burlison, about July 22, 2026. https://burlison.house.gov/media/press-releases/rep-burlison-introduces-uap-disclosure-act-2025-amendment-ndaa
[^3]: Department of War, "UFO" records portal, war.gov/UFO, tranche index as of December 2026. https://www.war.gov/UFO/
[^4]: "UFO Unclassified Dataset" v1.4.0, structured mirror of the war.gov/UFO tranche index (394 records across Releases 01-08), ufo-declassified.com, December 2026. https://ufo-declassified.com/dataset/uap-documents.csv
[^5]: Defense Intelligence Agency, Defense Warning Office, Acquisition Threat Support DIRDs DOW-UAP-D119 through D153, coded 1 December 2009, PURSUE Release 06. https://www.war.gov/UFO/
[^6]: Bigelow Aerospace Advanced Space Studies, "November 2009 Monthly Report," DOW-UAP-D173, PURSUE Release 07. https://www.war.gov/UFO/
[^7]: Metadata extraction pass over 516 PDFs (pypdf 6.19.0, exiftool 13.21, pdfinfo), internal research extraction files, run of 2026-12-05; war.gov/UFO tranche files. https://www.war.gov/UFO/
[^8]: Token-resolution diff of PURSUE D175 vs leaked unredacted copy, internal research extraction files working files and internal research extraction files lane.
[^9]: "Chief of Staff, Major General Richard A. Harrison," U.S. Central Command biography. https://www.centcom.mil/ABOUT-US/LEADERSHIP/Bio-Article-View/Article/4265811/chief-of-staff-major-general-richard-a-harrison/
[^10]: documents2.theblackvault.com file metadata for Tic_Tac_Full_Report1.pdf, BAASS Ten Month Report and exec-summary PDF (exiftool/pypdf, this run).
[^11]: documents3.theblackvault.com and tbv corpus metadata, `pdf_meta.tsv` this run; DIA FOIA capture set.
[^12]: dia-reading-room and dia-mil corpus XMP/Producer fields, `pdf_meta.tsv` this run; underlying scans via OmniPage CSDK 18 and HP MFP, January 2021 and March 2022.
[^13]: "UFO Unclassified Dataset" v1.4.0, ufo-declassified.com; GitHub `Starmadebydata/ufo-unclassified` commit c85ff08 (2026-11-25); Zenodo DOI 10.5281/zenodo.23854002.
