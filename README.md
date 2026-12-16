# AICS-204 | Generative AI Threats & Deepfake Forensics

<p align="center">
  <img src="https://img.shields.io/badge/ICDFA-Professional_Training-1F4B99?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Course-AICS--204-00599C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-AI_Security-8A2BE2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-Digital_Forensics-CC3333?style=for-the-badge" />
</p>

<p align="center">
  <b>Integrated Media Authenticity, Provenance & Digital Forensics Investigation</b>
</p>

<p align="center">
  A practical digital forensics laboratory focused on investigating synthetic media threats, detecting controlled media alterations, validating evidence integrity, and evaluating digital content provenance through reproducible forensic methodologies.
</p>

---

## Project Overview

**AICS-204: Generative AI Threats & Deepfake Forensics** is an integrated practical laboratory assessment designed to explore the security, authenticity, integrity, and provenance of digital media.

This project establishes a controlled Ubuntu Server forensic environment to examine synthetic image, audio, and video casefiles through structured evidence acquisition, metadata inspection, reference-based comparison, multimedia analysis, and cryptographic integrity verification.

The investigation emphasizes evidence-driven conclusions, reproducibility, forensic uncertainty, alternative hypotheses, and the distinction between conventional media manipulation and AI-generated synthetic content.

All supplied casefiles are synthetic educational demonstrations. The laboratory does not claim to provide a production-grade deepfake detection system.

## Objectives

- Deploy and secure an isolated Ubuntu Server forensic laboratory.
- Establish secure remote administration through OpenSSH and SSH tunnelling.
- Acquire and preserve digital evidence using SHA-256 hashing.
- Maintain a traceable chain of custody.
- Investigate image modifications and benign image-processing artefacts.
- Examine audio discontinuities and video frame-level anomalies.
- Evaluate media authenticity and digital provenance.
- Understand C2PA Content Credentials and cryptographic trust mechanisms.
- Assess false positives, false negatives, precision, recall, and classification thresholds.
- Produce reproducible forensic findings and professional technical documentation.

## Laboratory Architecture

```text
                   DIGITAL FORENSICS LABORATORY
                              |
                 +------------+------------+
                 |                         |
          Linux Workstation          Ubuntu Server
                 |                         |
          SSH Client / GitHub       OpenSSH Server
          Terminal / Browser        Python 3 / FFmpeg
                 |                         |
                 +------ SSH Tunnel -------+
                              |
                    Local Status Service
                       127.0.0.1:8765
                              |
                 +------------+------------+
                 |                         |
           Evidence Storage          Forensic Analysis
                 |                         |
          Original Casefiles         Image Analysis
          SHA-256 Inventory          Audio Analysis
          Chain of Custody           Video Analysis
                 |                         |
                 +------------+------------+
                              |
                     Provenance Validation
                              |
                    C2PA / Integrity Review
                              |
                   Forensic Technical Report
                              |
                       GitHub Submission
```

### Environment Specifications

| Component | Configuration |
|---|---|
| Server OS | Ubuntu Server 24.04 LTS |
| Workstation | Linux / Kali Linux |
| Virtualization | Isolated NAT / Host-only |
| Remote Access | OpenSSH |
| Authentication | SSH ED25519 |
| Programming | Python 3 |
| Image Processing | Pillow |
| Multimedia Analysis | FFmpeg / FFprobe |
| Metadata Analysis | ExifTool |
| Integrity Verification | SHA-256 |
| Provenance | C2PA concepts |
| Version Control | Git / GitHub |

## Repository Structure

```text
AICS-204-Deepfake-Forensics/
│
├── README.md
│
├── docs/
│   ├── assignment-brief.md
│   ├── laboratory-architecture.md
│   ├── methodology.md
│   └── references.md
│
├── lab01-ubuntu-evidence/
│   ├── scripts/
│   ├── evidence/
│   ├── screenshots/
│   ├── hash_inventory.csv
│   └── chain_of_custody.csv
│
├── lab02-image-forensics/
│   ├── scripts/
│   ├── results/
│   ├── screenshots/
│   └── analysis.md
│
├── lab03-audio-video-forensics/
│   ├── scripts/
│   ├── results/
│   ├── screenshots/
│   └── analysis.md
│
├── lab04-provenance/
│   ├── scripts/
│   ├── results/
│   ├── provenance_analysis.md
│   └── c2pa_analysis.md
│
├── reports/
│   ├── forensic_report.md
│   └── forensic_report.pdf
│
├── worksheets/
│   ├── Media_Analysis_Matrix.csv
│   └── validation_metrics/
│
└── requirements.txt
```

## Practical Laboratory Modules

### Lab 01 – Ubuntu Server & Digital Evidence Acquisition

**Assessment Weight: 20 Marks**

Establishes the secure forensic infrastructure and evidence preservation workflow.

Key activities:

- Ubuntu Server deployment and configuration.
- OpenSSH installation and secure remote access.
- ED25519 SSH key authentication.
- SCP-based laboratory package acquisition.
- SSH local port forwarding.
- Laboratory environment preparation.
- SHA-256 evidence inventory generation.
- Chain-of-custody documentation.

**Expected Deliverables:**
- Laboratory environment screenshots.
- SSH authentication evidence.
- SSH tunnelling verification.
- SHA-256 inventory CSV.
- Completed chain-of-custody log.

### Lab 02 – Synthetic Image & Deepfake Indicator Forensics

**Assessment Weight: 25 Marks**

Investigates controlled image alterations and evaluates the limitations of image-based forensic indicators.

Key activities:

- Image metadata inspection using ExifTool.
- Reference-to-query image comparison.
- Pixel difference analysis.
- Image residual visualization.
- JPEG recompression analysis.
- Benign contrast-adjustment comparison.
- False-positive interpretation.
- Alternative hypothesis development.

**Expected Deliverables:**
- Image triage metrics.
- Difference maps.
- Metadata comparison.
- Benign processing control results.
- Image forensic analysis report.

### Lab 03 – Synthetic Audio & Video Forensics

**Assessment Weight: 25 Marks**

Examines multimedia discontinuities and evaluates reference-based audio and video comparison techniques.

Key activities:

- WAV technical metadata inspection.
- Audio waveform and reference-difference analysis.
- Quarter-second difference window evaluation.
- Video codec and stream inspection.
- Frame-level comparison.
- Temporal anomaly identification.
- Multimodal evidence interpretation.
- Technical limitation assessment.

**Expected Deliverables:**
- Audio metrics JSON.
- Video metrics JSON.
- FFprobe technical outputs.
- Audio/video comparison results.
- Multimedia forensic analysis report.

### Lab 04 – Digital Provenance & C2PA Validation

**Assessment Weight: 30 Marks**

Evaluates digital evidence integrity, provenance claims, cryptographic validation, and forensic reporting.

Key activities:

- SHA-256 manifest verification.
- Modified-copy integrity testing.
- Original evidence preservation.
- Unsigned manifest analysis.
- C2PA Content Credentials examination.
- False-positive and false-negative evaluation.
- Precision, recall, accuracy, and FPR calculations.
- Forensic conclusion development.

**Expected Deliverables:**
- Provenance verification results.
- C2PA technical comparison.
- Validation metrics.
- Provenance analysis.
- Final forensic technical report.

## Technology Stack

<p align="center">
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenSSH-333333?style=for-the-badge&logo=openssh&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" />
  <img src="https://img.shields.io/badge/Pillow-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/ExifTool-444444?style=for-the-badge" />
  <img src="https://img.shields.io/badge/C2PA-005A9C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SHA--256-Cryptographic_Hashing-6A5ACD?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Linux_Forensics-333333?style=for-the-badge" />
</p>

## Evidence Management & Forensic Methodology

The investigation follows a structured evidence-handling workflow:

1. **Identification** – Identify and document authorised digital media.
2. **Acquisition** – Acquire original casefiles and record their metadata.
3. **Preservation** – Preserve original evidence without modification.
4. **Integrity Verification** – Calculate and compare SHA-256 digests.
5. **Examination** – Perform controlled forensic analysis.
6. **Documentation** – Record commands, timestamps, tools, metrics, and outputs.
7. **Interpretation** – Distinguish observations from forensic inferences.
8. **Reporting** – Produce qualified conclusions supported by evidence.

### Forensic Principles

- Evidence integrity does not automatically establish authenticity.
- A matching SHA-256 digest does not identify the original publisher.
- Missing EXIF metadata does not prove AI generation.
- Error Level Analysis (ELA) does not independently establish manipulation.
- Audio discontinuities do not prove voice cloning.
- Repeated video frames do not independently establish deepfake generation.
- Unsigned JSON hash inventories are not equivalent to signed C2PA credentials.

## Assessment & Deliverables

| Assessment | Marks |
|---|---:|
| Lab 01 – Ubuntu & Evidence Acquisition | 20 |
| Lab 02 – Image Forensics | 25 |
| Lab 03 – Audio & Video Forensics | 25 |
| Lab 04 – Provenance & Final Investigation | 30 |
| **Total** | **100** |

Final submission includes:

- Professional PDF forensic report.
- Reproducible GitHub repository.
- Laboratory scripts and command history.
- Screenshots and supporting evidence.
- SHA-256 inventory.
- Chain-of-custody documentation.
- Image, audio, and video analysis outputs.
- Provenance and C2PA assessment.
- Completed media analysis worksheets.

## Ethical & Legal Considerations

This laboratory is conducted exclusively using Academy-provided synthetic educational casefiles or other expressly authorised material.

All original evidence must remain unchanged. Analytical transformations must be documented, and sensitive credentials must never be published.

Forensic conclusions must remain proportional to the available evidence. No individual indicator should be presented as definitive proof of AI-generated media.

AI-assisted writing or analysis must be disclosed in accordance with the assessment requirements.

## References & Technical Documentation

- [NIST – Reducing Risks Posed by Synthetic Content](https://www.nist.gov/publications/reducing-risks-posed-synthetic-content-overview-technical-approaches-digital-content)
- [NIST – Generative AI Risk Management Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)
- [C2PA – Technical Specifications](https://spec.c2pa.org/specifications/)
- [Ubuntu Server – OpenSSH Documentation](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [ExifTool Documentation](https://exiftool.org/)
- [Pillow Documentation](https://pillow.readthedocs.io/en/stable/)
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [NIST – Open Media Forensics Challenge](https://mfc.nist.gov/)

---

## Project Status

**Course:** AICS-204 – Generative AI Threats & Deepfake Forensics  
**Assessment:** Integrated Practical Laboratory Assessment  
**Framework:** Four-Module Digital Forensics Investigation  
**Total Assessment Weight:** 100 Marks

---

<p align="center">
  <b>Evidence-Based Investigation | Reproducible Forensics | Responsible AI Security</b>
</p>

<p align="center">
  <i>Understanding the authenticity, integrity, and provenance of digital media in the age of Generative AI.</i>
</p>
