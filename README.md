# Applied Cryptographic Ciphers & Digital Forensics Investigation Toolkit

[![Security](https://img.shields.io/badge/Domain-Cybersecurity%20%2F%20Digital%20Forensics-red)](https://www.nist.gov/)
[![Cryptography](https://img.shields.io/badge/Crypto-AES%20%7C%20RSA%20%7C%20SHA--256-blue)](#1-applied-cryptographic-ciphers--key-exchange)
[![Forensics](https://img.shields.io/badge/Forensics-FTK%20%7C%20Volatility%20%7C%20Autopsy-green)](#2-digital-forensics-investigation--artifact-acquisition)
[![Standard](https://img.shields.io/badge/Compliance-ISO%2F%20IEC%2027037%20Chain%20of%20Custody-orange)](#3-evidentiary-integrity--chain-of-custody)

A comprehensive applied cybersecurity engineering toolkit and empirical investigation report covering **modern & classical cryptographic ciphers**, **cryptanalysis**, **digital forensics memory/disk image acquisition**, and **evidentiary artifact reconstruction** adhering to ISO/IEC 27037 digital evidence standards.

---

## 📌 Executive Summary & Technical Deliverables

| Investigation Domain | Methodologies & Tools | Forensic / Cryptographic Benefit |
| :--- | :--- | :--- |
| **Symmetric Encryption** | AES-256 (CBC/GCM), DES, 3DES, Stream/Block Ciphers | Confidentiality assurance against eavesdropping |
| **Asymmetric Cryptography** | RSA-2048/4096, Diffie-Hellman, Digital Signatures | Non-repudiation, identity verification & key exchange |
| **Data Integrity & Hashing** | SHA-256, SHA-3, HMAC, Collision Resistance | Bit-level tamper detection & forensic verification |
| **Memory & Disk Forensics** | Volatility, FTK Imager, Autopsy, Hex Inspection | Volatile RAM artifact extraction & deleted file carving |
| **Network & Steganography** | Wireshark Packet Inspection, Steganographic Carving | Covert channel discovery & exfiltration attribution |

---

## 🏗️ Digital Forensics Investigation & Chain of Custody Pipeline

```mermaid
flowchart TD
    A[Digital Incident / Target Endpoint] --> B[Live Volatile Memory Acquisition (RAM Dump)]
    A --> C[Bit-Stream Physical Disk Imaging (Raw / E01)]
    
    subgraph EvidenceIntegrity["Forensic Integrity Verification"]
        B & C --> D[Generate Cryptographic Hashes: MD5 & SHA-256]
        D --> E[Immutable Chain of Custody Log Entry]
    end
    
    subgraph ArtifactAnalysis["Deep Forensic Investigation & Reconstruction"]
        E --> F[Memory Analysis: Injected DLLs, Rogue Processes & Sockets]
        E --> G[File System Analysis: MFT, USN Journal & Inode Structures]
        E --> H[Operating System Artifacts: Registry Hives, Prefetch, Shimcache]
        E --> I[Network Packet PCAP: Command & Control (C2) Exfiltration]
    end
    
    F & G & H & I --> J[Evidentiary Correlation & Incident Timeline]
    J --> K[Executive Incident Response & Forensic Report]
```

---

## ⚙️ Core Technical Modules

### 1. Applied Cryptographic Ciphers & Key Exchange
* **Block vs. Stream Ciphers:** Practical evaluation of operational modes (ECB, CBC, CTR, GCM) demonstrating initialization vector (IV) importance and padding oracle vulnerability mitigation.
* **Public-Key Cryptosystems:** Mathematical implementation and security proofs of RSA modular exponentiation, prime factor generation, and Diffie-Hellman forward secrecy.
* **Message Authentication Codes (MAC):** Keyed-hash construction (HMAC-SHA256) ensuring both data integrity and origin authenticity across untrusted networks.

### 2. Digital Forensics Investigation & Artifact Acquisition
* **Dead-Box & Live Acquisition:** Bit-by-bit physical drive duplication ensuring zero modification of source storage media (hardware write-blocker compliance).
* **Volatile Memory Forensics (RAM Analysis):** Kernel pool inspection, extraction of plaintext credentials, active network connections, and unlinking of rootkit modules.
* **Timeline Analysis & Log Correlation:** Chronological reconstruction across Windows Event Logs, Sysmon, Linux audit logs, and web server transaction trails.

### 3. Evidentiary Integrity & Chain of Custody
* **Hash Parity Assurance:** Automated dual-hash verification (SHA-256 and MD5) recorded pre-acquisition and post-analysis to satisfy court admissibility standards.
* **Anti-Forensics Countermeasures:** Detection of timestamp tampering (timestomping), secure-wiping signatures, and hidden steganographic payload extraction.

---

## 📂 Repository File Structure

```text
├── README.md                                                       # Master technical documentation
├── Cryptography & Digital Forensics.pdf                            # Full comprehensive 70% major engineering report
├── ciphers/                                                        # Cryptographic algorithms & test harnesses
│   ├── symmetric_ciphers.py                                        # AES-256 GCM & CBC encryption modules
│   ├── asymmetric_rsa.py                                           # RSA key generation, signing & verification
│   └── hashing_integrity.py                                        # HMAC and SHA-256 verification utilities
└── forensics/                                                      # Forensic triage & extraction scripts
    ├── artifact_timeline_extractor.py                              # Event log & prefetch timeline parser
    └── memory_dump_analyzer.sh                                     # Automated volatile triage wrapper
```

---

## 📑 Technical Documentation & Major Deliverables

* 📄 **[Comprehensive Cryptography & Digital Forensics Report](./Cryptography%20%26%20Digital%20Forensics.pdf):** Complete 70% capstone project deliverable detailing cipher mathematical proofs, digital forensic artifact analysis, memory acquisition logs, and legal chain of custody documentation.

---

## 👤 Author
**Sai Charan**  
*Student ID: 20041614*  
*MSc in Cyber Security · Advanced Cryptography & Digital Forensics*  
* [GitHub Profile](https://github.com/SaiCharan1198)
