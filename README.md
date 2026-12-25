# Awesome-Identity-Verification-IDV

# Top Identity Verification (IDV) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Digital KYC/KYB Onboarding, Document OCR & MRZ/NFC Verification, Facial Biometrics & Liveness Detection, AML Sanctions Screening & Self-Sovereign Credentials*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Identity Verification (IDV)**. These systems verify user and business identities during digital onboarding—combining government ID document OCR and MRZ/NFC chip validation, selfie-to-ID facial matching, active/passive liveness detection (anti-spoofing), PEP/sanctions AML screening, and verifiable digital identity credentials.

**Examples** include Stripe Identity, Persona, Onfido (Entrust), Jumio, Veriff, Socure, Trulioo, Sumsub, IDnow, and AU10TIX (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for facial recognition & liveness detection (`InsightFace`, `DeepFace`, `FaceNet-PyTorch`, `Silent-Face-Anti-Spoofing`), government ID & passport MRZ/OCR parsers (`PassportEye`, `PaddleOCR`, `DocTR`, `Regula Document Reader Open SDK`), AML/KYC sanctions screening (`OpenSanctions & Yente`), and decentralized verifiable credentials / digital wallets (`Hyperledger Aries / Credo`, `OpenID4VC / walt.id`, `MOSIP`) — ideal for fintech engineers, trust & safety architects, compliance teams, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Identity](https://stripe.com)**  
  Developer-first identity verification API capturing government IDs, selfie biometrics, and SSN/tax ID checks with Stripe Dashboard review workflows and global document coverage.

- **[Persona](https://withpersona.com)**  
  Configurable identity infrastructure platform uniting no-code KYC/KYB onboarding flows, government ID & database verifications, reusable identities, and graph fraud detection.

- **[Onfido (Entrust Identity Verification)](https://onfido.com)**  
  AI-powered digital identity verification suite combining document authenticity checks, biometric facial motion/liveness verification, and automated compliance orchestration.

- **[Jumio](https://jumio.com)**  
  End-to-end enterprise identity verification, eKYC, and AML screening platform featuring automated ID extraction, liveness detection, and risk scoring across 200+ countries.

- **[Veriff](https://veriff.com)**  
  AI-native identity verification and fraud prevention platform offering video-first document checks, biometric authentication, age verification, and AML compliance.

- **[Socure](https://socure.com)**  
  Predictive digital identity verification and fraud platform uniting deterministic/probabilistic identity graph resolution, document/biometric KYC, and KYB onboarding.

- **[Trulioo](https://trulioo.com)**  
  Global identity verification network connecting businesses to hundreds of authoritative data sources, watchlists, document checks, and business registries worldwide.

- **[Sumsub](https://sumsub.com)**  
  All-in-one verification platform covering KYC, KYB, transaction monitoring, Travel Rule crypto compliance, and reusable identity onboarding across global jurisdictions.

- **[IDnow](https://idnow.io)**  
  European identity proofing platform providing AutoIdent AI verification, VideoIdent live agent checks, eIDAS qualified electronic signatures, and NFC eID reading.

- **[AU10TIX](https://au10tix.com)**  
  Automated global identity verification and risk intelligence suite specializing in synthetic fraud detection, forensic document authentication, and biometric liveness checks.

## Open-Source GitHub Projects

- **[InsightFace (`deepinsight/insightface`)](https://github.com)**  
  MIT-licensed state-of-the-art 2D and 3D deep face analysis library (`ArcFace`, `RetinaFace`, `SCRFD`) powering self-hosted selfie-to-ID facial matching and biometric verification pipelines.

- **[DeepFace (`serengil/deepface`)](https://github.com)**  
  MIT-licensed lightweight Python face recognition and facial attribute analysis framework wrapping `ArcFace`, `Facenet512`, `VGG-Face`, and anti-spoofing liveness detectors behind a REST API.

- **[Silent-Face-Anti-Spoofing (`minivision-ai/Silent-Face-Anti-Spoofing`)](https://github.com)**  
  Apache-2.0 passive face liveness detection models defending biometric onboarding against printed photos, screen replays, and 3D mask spoofing attacks.

- **[PassportEye (`konstantint/PassportEye`)](https://github.com)**  
  MIT-licensed Python library and CLI extracting and checksum-validating ICAO 9303 Machine Readable Zones (MRZ) from passports, national IDs, and visas.

- **[PaddleOCR (`PaddlePaddle/PaddleOCR`)](https://github.com)**  
  Apache-2.0 multilingual OCR and document layout parsing toolkit widely used in self-hosted KYC pipelines to extract structured fields from driver's licenses, passports, and utility bills.

- **[DocTR (`mindee/doctr`)](https://github.com)**  
  Apache-2.0 end-to-end Document Text Recognition library by Mindee built on PyTorch and TensorFlow for high-accuracy identity card and KYC document OCR.

- **[OpenSanctions & Yente (`opensanctions/yente`)](https://github.com)**  
  MIT-licensed self-hosted AML/KYC entity-matching API screening users and companies against global sanctions lists (OFAC, EU, UN), Politically Exposed Persons (PEPs), and criminal watchlists.

- **[MOSIP - Modular Open Source Identity Platform (`mosip/mosip-platform`)](https://github.com)**  
  MPL-2.0 national-scale foundational digital identity platform enabling governments and organizations to issue, deduplicate (ABIS), and authenticate biometric digital IDs.

- **[walt.id Identity Stack (`walt-id/waltid-identity`)](https://github.com)**  
  Apache-2.0 all-in-one open-source solution for Verifiable Credentials (W3C VCs), Decentralized Identifiers (DIDs), OIDC4VC, and EU Digital Identity (EUDI) compliant wallets.

- **[OpenWallet Foundation Credo (`openwallet-foundation/credo-ts`)](https://github.com)**  
  Apache-2.0 TypeScript framework (formerly Hyperledger Aries Framework JavaScript) for building interoperable digital identity wallets, credential issuers, and verifiers.

- **[ACA-Py - Aries Cloud Agent Python (`openwallet-foundation/acapy`)](https://github.com)**  
  Apache-2.0 production-grade Python agent for issuing, holding, and verifying cryptographically signed reusable identity credentials over DIDComm and OpenID4VC.

- **[CompreFace (`exadel-inc/CompreFace`)](https://github.com)**  
  Apache-2.0 self-hosted, Docker-deployable face recognition microservice offering REST APIs for face verification, detection, and landmark extraction without ML expertise.

- **[JMRTD (`jmrtd` / `topics/icao-9303`)](https://github.com)**  
  LGPL-3.0 open-source Java/Android implementation of ICAO 9303 ePassport standards enabling mobile apps to read and cryptographically verify NFC biometric chips (BAC/PACE/EAC) in passports.

- **[mrz (`Arg0s1080/mrz`)](https://github.com)**  
  GPL-3.0 Python library for parsing and validating ICAO 9303 TD1, TD2, TD3, MRVA, and MRVB Machine Readable Zone check digits on travel and identity documents.

- **[Tesseract OCR (`tesseract-ocr/tesseract`)](https://github.com)**  
  Apache-2.0 foundational open-source OCR engine supporting 100+ languages and custom trained models for extracting text from identity documents and proof-of-address statements.

- **[Bionic-Face / FaceNet-PyTorch (`timesler/facenet-pytorch`)](https://github.com)**  
  MIT-licensed PyTorch implementation of MTCNN face detection and InceptionResnetV1 embeddings for building custom selfie-to-ID similarity scoring services.

- **[Zingg (`zinggAI/zingg`)](https://github.com)**  
  AGPL-3.0 open-source scalable entity resolution engine built on Apache Spark for deduplicating customer KYC profiles and resolving KYB corporate ownership graphs.

### Additional Strong Open-Source Options

- **[Hyperledger AnonCreds (`hyperledger/anoncreds-rs`)](https://github.com)** for zero-knowledge proof (ZKP) verifiable credentials allowing users to prove age (>18) or residency without revealing full birthdates or addresses.
- **[Keycloak (`keycloak/keycloak`)](https://github.com)** for bridging verified KYC/IDV identity assertions into standard OAuth 2.0 / OIDC login sessions and step-up authentication flows.
- **[Temporal (`temporalio/temporal`)](https://github.com)** for orchestrating multi-step KYC/KYB onboarding workflows (document OCR -> biometric liveness -> AML screening -> manual review queues).
- **[Label Studio (`HumanSignal/label-studio`)](https://github.com)** for building internal compliance analyst review queues to audit flagged ID documents and edge-case KYC submissions.
- **[Presidio (`microsoft/presidio`)](https://github.com)** for automatically redacting and masking sensitive PII (passport numbers, SSNs, Aadhaar/PAN, addresses) in logs and compliance archives.
