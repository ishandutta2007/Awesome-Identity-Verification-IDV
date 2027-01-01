<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Identity Verification (IDV) Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome-Identity-Verification-IDV

## 🌐 Top Identity Verification (IDV) Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Digital KYC/KYB Onboarding, Document OCR & MRZ/NFC Verification, Facial Biometrics & Liveness Detection, AML Sanctions Screening & Self-Sovereign Credentials*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Identity Verification (IDV)**. These systems verify user and business identities during digital onboarding—combining government ID document OCR and MRZ/NFC chip validation, selfie-to-ID facial matching, active/passive liveness detection (anti-spoofing), PEP/sanctions AML screening, and verifiable digital identity credentials.



**Examples** include Stripe Identity, Persona, Onfido (Entrust), Jumio, Veriff, Socure, Trulioo, Sumsub, IDnow, and AU10TIX (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for facial recognition & liveness detection (`InsightFace`, `DeepFace`, `FaceNet-PyTorch`, `Silent-Face-Anti-Spoofing`), government ID & passport MRZ/OCR parsers (`PassportEye`, `PaddleOCR`, `DocTR`, `Regula Document Reader Open SDK`), AML/KYC sanctions screening (`OpenSanctions & Yente`), and decentralized verifiable credentials / digital wallets (`Hyperledger Aries / Credo`, `OpenID4VC / walt.id`, `MOSIP`) — ideal for fintech engineers, trust & safety architects, compliance teams, and open-source builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)

## 📊 Sector Overview & Market Dynamics

The global Identity Verification (IDV) market is estimated at **$15.5 billion to $19.8 billion in 2026** (growing at ~11%–15% CAGR), driven by AI-generated deepfake fraud, strict KYC/AML regulations, and digital onboarding. The sector exhibits a **hybrid market structure**: concentrated at the top among legacy data and credit bureaus (e.g., LexisNexis, Experian, Equifax, Thales), while **highly fragmented** below across specialized point-solution startups, regional eIDAS/compliance providers, and modular orchestration platforms.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Identity](https://stripe.com)** | Developer-first identity verification API capturing government IDs, selfie biometrics, and SSN/tax ID checks with Stripe Dashboard review workflows and global document coverage. | **$1.50/verification** (Document + Selfie); **$0.50/lookup** (ID number/SSN) | **First 50 verifications free** (forever) | **$159B valuation** (Feb 2026 tender offer; ~$6.8B 2025 net revenue) |
| **[Socure](https://socure.com)** | Predictive digital identity verification and fraud platform uniting deterministic/probabilistic identity graph resolution, document/biometric KYC, and KYB onboarding. | **Custom enterprise quote** (API & volume-based) | **No self-serve free tier or trial** (sales-led PoC/demo only) | **$5.2B valuation** (Aug 2026; $364M ARR) |
| **[Persona](https://withpersona.com)** | Configurable identity infrastructure platform uniting no-code KYC/KYB onboarding flows, government ID & database verifications, reusable identities, and graph fraud detection. | **Starts at $250/month** (Essential plan, ~500 checks included; ~$1.50/extra check) | **Startup Program: 500 free verifications/month** for up to 12 months (no permanent free tier) | **$2.0B valuation** (Series D, 2025) |
| **[Trulioo](https://trulioo.com)** | Global identity verification network connecting businesses to hundreds of authoritative data sources, watchlists, document checks, and business registries worldwide. | **Starts at ~$99/month** (entry-level portal/tier; usage-based for enterprise) | **Sales-led sandbox / trial only** (no public self-serve free tier) | **$1.75B–$1.8B valuation** (~$70M–$150M est. ARR) |
| **[Veriff](https://veriff.com)** | AI-native identity verification and fraud prevention platform offering video-first document checks, biometric authentication, age verification, and AML compliance. | **Starts at $0.80/check** (Essential plan, ~$49/month minimum) | **15-day free trial** with **50 free live verifications** (+ unlimited sandbox) | **$1.5B valuation** (Series C; >$100M ARR) |
| **[Onfido (Entrust Identity Verification)](https://onfido.com)** | AI-powered digital identity verification suite combining document authenticity checks, biometric facial motion/liveness verification, and automated compliance orchestration. | **Custom enterprise quote** (~$10,000/year minimum est., ~$1.00–$2.00+/check) | **No self-serve free tier or trial** (sales-led demo/sandbox only) | **$400M–$650M acquisition valuation** (acquired by Entrust, 2024; >$130M–$140M prior revenue) |
| **[IDnow](https://idnow.io)** | European identity proofing platform providing AutoIdent AI verification, VideoIdent live agent checks, eIDAS qualified electronic signatures, and NFC eID reading. | **Custom enterprise quote** (module- & volume-based) | **No free tier or free trial** (sales-led demo only) | **$295M acquisition valuation** (Corsair Capital, Mar 2025; ~€79M / ~$83M–$86M revenue) |
| **[AU10TIX](https://au10tix.com)** | Automated global identity verification and risk intelligence suite specializing in synthetic fraud detection, forensic document authentication, and biometric liveness checks. | **Starts at ~$1.00/feature/check** (modular enterprise pricing) | **No free tier or free trial** (sales-led demo only) | **$260M valuation** (Series C; ~$34.6M est. revenue) |
| **[Jumio](https://jumio.com)** | End-to-end enterprise identity verification, eKYC, and AML screening platform featuring automated ID extraction, liveness detection, and risk scoring across 200+ countries. | **Custom enterprise quote** (~$0.30–$2.00+/check historical range) | **No free tier or free trial** (sales-led demo only) | **~$250M est. revenue** (valuation undisclosed; >$200M funding) |
| **[Sumsub](https://sumsub.com)** | All-in-one verification platform covering KYC, KYB, transaction monitoring, Travel Rule crypto compliance, and reusable identity onboarding across global jurisdictions. | **Starts at $1.35/verification** (Basic plan, **$149/month minimum**) | **14-day free trial** with up to **50 free live checks** | **~$120M valuation** (Series B; ~$85M–$100M est. ARR) |
| **[secuveri](https://secuveri.com)** | Swiss identity and age verification API covering ID documents with NFC chip reading, selfie liveness and face match, morph and deepfake detection, sanctions/PEP screening and proof of address, plus swiyu (Swiss E-ID wallet) credentials in beta. | **CHF 0.89/verification** (ID check; KYC + AML CHF 1.19, age check CHF 0.29) | **50 verifications free every month**, free sandbox, CHF 50 live credit on approval | **Early stage** (Swiss GmbH, founded 2026) |



## 🛠️ Open-Source GitHub Projects

- **[PaddleOCR (`PaddlePaddle/PaddleOCR`)](https://github.com/PaddlePaddle/PaddleOCR)** <a href="https://github.com/PaddlePaddle/PaddleOCR/stargazers"><img src="https://img.shields.io/github/stars/PaddlePaddle/PaddleOCR?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache-2.0 multilingual OCR and document layout parsing toolkit widely used in self-hosted KYC pipelines to extract structured fields from driver's licenses, passports, and utility bills.

- **[face_recognition (`ageitgey/face_recognition`)](https://github.com/ageitgey/face_recognition)** <a href="https://github.com/ageitgey/face_recognition/stargazers"><img src="https://img.shields.io/github/stars/ageitgey/face_recognition?style=social&color=white" alt="GitHub_Stars"></a>  
  MIT-licensed Python and CLI library built on `dlib`'s deep learning face recognition model for straightforward selfie-to-ID facial comparison and matching.

- **[InsightFace (`deepinsight/insightface`)](https://github.com/deepinsight/insightface)** <a href="https://github.com/deepinsight/insightface/stargazers"><img src="https://img.shields.io/github/stars/deepinsight/insightface?style=social&color=white" alt="GitHub_Stars"></a>  
  MIT-licensed state-of-the-art 2D and 3D deep face analysis library (`ArcFace`, `RetinaFace`, `SCRFD`) powering self-hosted selfie-to-ID facial matching and biometric verification pipelines.

- **[DeepFace (`serengil/deepface`)](https://github.com/serengil/deepface)** <a href="https://github.com/serengil/deepface/stargazers"><img src="https://img.shields.io/github/stars/serengil/deepface?style=social&color=white" alt="GitHub_Stars"></a>  
  MIT-licensed lightweight Python face recognition and facial attribute analysis framework wrapping `ArcFace`, `Facenet512`, `VGG-Face`, and anti-spoofing liveness detectors behind a REST API.

- **[CompreFace (`exadel-inc/CompreFace`)](https://github.com/exadel-inc/CompreFace/stargazers"><img src="https://img.shields.io/github/stars/exadel-inc/CompreFace?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache-2.0 self-hosted, Docker-based face recognition service offering REST APIs for face detection, verification, and identification without requiring ML expertise.

- **[DocTR (`mindee/doctr`)](https://github.com/mindee/doctr)** <a href="https://github.com/mindee/doctr/stargazers"><img src="https://img.shields.io/github/stars/mindee/doctr?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache-2.0 end-to-end Document Text Recognition library by Mindee built on PyTorch and TensorFlow for high-accuracy identity card and KYC document OCR.

- **[FaceNet-PyTorch (`timesler/facenet-pytorch`)](https://github.com/timesler/facenet-pytorch)** <a href="https://github.com/timesler/facenet-pytorch/stargazers"><img src="https://img.shields.io/github/stars/timesler/facenet-pytorch?style=social&color=white" alt="GitHub_Stars"></a>  
  MIT-licensed PyTorch implementation of MTCNN face detection and InceptionResnetV1 embeddings for building custom selfie-to-ID similarity scoring services.

- **[Silent-Face-Anti-Spoofing (`minivision-ai/Silent-Face-Anti-Spoofing`)](https://github.com/minivision-ai/Silent-Face-Anti-Spoofing)** <a href="https://github.com/minivision-ai/Silent-Face-Anti-Spoofing/stargazers"><img src="https://img.shields.io/github/stars/minivision-ai/Silent-Face-Anti-Spoofing?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache-2.0 passive face liveness detection models defending biometric onboarding against printed photos, screen replays, and 3D mask spoofing attacks.

- **[PassportEye (`konstantint/PassportEye`)](https://github.com/konstantint/PassportEye)** <a href="https://github.com/konstantint/PassportEye/stargazers"><img src="https://img.shields.io/github/stars/konstantint/PassportEye?style=social&color=white" alt="GitHub_Stars"></a>  
  MIT-licensed Python library and CLI extracting and checksum-validating ICAO 9303 Machine Readable Zones (MRZ) from passports, national IDs, and visas.

- **[Credo (`openwallet-foundation/credo-ts`)](https://github.com/openwallet-foundation/credo-ts)** <a href="https://github.com/openwallet-foundation/credo-ts/stargazers"><img src="https://img.shields.io/github/stars/openwallet-foundation/credo-ts?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache-2.0 TypeScript framework (formerly Aries Framework JavaScript) for building decentralized self-sovereign identity (SSI) agents, digital wallets, and verifiable credential issuers.

- **[walt.id (`walt-id/waltid-identity`)](https://github.com/walt-id/waltid-identity)** <a href="https://github.com/walt-id/waltid-identity/stargazers"><img src="https://img.shields.io/github/stars/walt-id/waltid-identity?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache-2.0 all-in-one open-source identity, wallet, and verifiable credentials infrastructure supporting OpenID4VC, eIDAS 2.0, and W3C Verifiable Credentials.

- **[OpenSanctions & Yente (`opensanctions/yente`)](https://github.com/opensanctions/yente)** <a href="https://github.com/opensanctions/yente/stargazers"><img src="https://img.shields.io/github/stars/opensanctions/yente?style=social&color=white" alt="GitHub_Stars"></a>  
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

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Identity-Verification-IDV&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Identity-Verification-IDV&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Identity-Verification-IDV**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new SaaS platforms or open-source IDV tools
- 📢 **Sharing** it with your team, fintech builders, and compliance/trust & safety peers
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates
