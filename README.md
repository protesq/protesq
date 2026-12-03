<p align="center">
  <img src="./siem.svg" alt="ARIF-SIEM live event console" width="100%" />
</p>

---

### 🧾 `index=profile sourcetype=analyst | table field value`

| field          | value                                                            |
|----------------|------------------------------------------------------------------|
| `analyst`      | Arif                                                             |
| `role`         | SOC Analyst                                                      |
| `organization` | Kilit Group · IT Department · Security Operations Center         |
| `mission`      | Monitor 👁️ · Detect 🔍 · Analyze 🧠 · Respond ⚡                 |
| `side_quest`   | Automating security workflows with Python 🐍                     |
| `status`       | ![online](https://img.shields.io/badge/status-on_duty-00c853?style=flat-square) |

---

### 🎓 `index=education | sort -year`

| severity | degree                                        | institution          | status |
|:--------:|-----------------------------------------------|----------------------|:------:|
| 🔴 HIGH  | M.Sc. Management Information Systems          | Gazi University      | ✅ CLOSED |
| 🟠 MED   | B.Sc. Management Information Systems          | Aksaray University   | ✅ CLOSED |
| 🟡 LOW   | B.A. Economics                                | Akdeniz University   | ✅ CLOSED |

---

### 🛠️ `index=toolkit | stats count by category`

| category      | assets |
|---------------|--------|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) |
| **Platform**  | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| **Security**  | ![SIEM](https://img.shields.io/badge/SIEM-monitoring-red?style=flat-square) ![Incident Response](https://img.shields.io/badge/Incident-Response-orange?style=flat-square) ![Threat Hunting](https://img.shields.io/badge/Threat-Hunting-purple?style=flat-square) |

---

### 📡 `index=contact | where channel="active"`

```diff
+ [CONNECT] instagram  ->  @developedbyarif
```

[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/developedbyarif)

```diff
! [EOF] No further events. Stay patched, stay safe. 🛡️
```
