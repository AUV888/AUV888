# 👋 Hi, I'm AUV888

### 🎓 CS Student [@BUPT](https://www.bupt.edu.cn) <img src="./bupt.png" alt="BUPT" width="94" height="25"> | Former SWE Intern  [@Kwai (Kuaishou)](https://github.com/kwai) <img src="./kwai.png" alt="Kwai" width="25" height="25">

I build systems, write code, and learn by doing. Formerly, I interned at **Kwai (Kuaishou)**, working as a Forward Deployed Engineer with Java and TypeScript, making promotions more effective. I also have a soft spot for C — it's where I feel most at home.

---

## 🧰 What I Work With

- **Languages:** C, Java, Python, TypeScript
- **Areas:** Backend development, system programming
- **Tools:** Linux, Git, whatever gets the job done

---

## 🏗️ Projects I'm Proud Of
### **🚀 [SND (SND's Non-recursive DNS)](https://github.com/AUV888/DNS_Relay):** A lightweight, high-performance DNS relay server implemented in C.

- **Language:** C on Linux, with GNU-style command-line arguments
- **Platform:** Linux / WSL2 only; macOS is no longer supported because the multi-threaded version depends on Linux eBPF
- **Performance:** **346,280 QPS** (full cache) · **9,218 QPS** (zero cache)
- **Architecture:** Physical-core-aware multi-threading with private per-worker `SO_REUSEPORT` sockets and an eBPF `SK_REUSEPORT` selector that distributes packets independently of the 4-tuple
- **Highlights:** Zero-allocation cache-hit fast path, DNS parsing and forwarding, sharded cache/ID tables, thread-tagged binary logging, and log parser
- **Reproducibility:** CPU-pinned, multi-client `dnsperf` scripts and a step-by-step artifact evaluation guide; benchmark results can be reproduced quickly
- **Evaluation:** Scored **99/100** in the course project and delivered the best performance in the cohort

---

## 📌 Currently

- Doing my best to learn OS & DB @ BUPT
- Attempting to do research focusing on Net & Sys
- Exploring systems-level programming

---

## 📫 Reach Me

Issues and PRs are welcome — I keep my email private.

---
*Building things, one commit at a time.*
