# Mini AI Cybersecurity Assistant

**ENSP355 – AI in Cyber Security | Capstone (100 marks)** · K.R. Mangalam University, School of Engineering & Technology
**Author:** Anish Tanwar · Roll No. 2401010244

One assistant that accepts a **message** and a **login-activity record**, then:
checks suspicious keywords (rule-based AI) → predicts with a **Decision Tree** → runs a small **neural network (4-8-4-1)** → **explains** the result → **masks** e-mail/IP/account IDs → assigns **Low / Medium / High risk** → recommends a safe action → requests **human review** for High risk, model conflict or low confidence.

> ⚠️ Educational project. Only synthetic/sanitized data is used. Never open suspicious links, run malware, scan networks or test live accounts. The assistant is decision support and never blocks accounts automatically.

## Architecture

```
message + login record
        │
 1 Input & Privacy  ── clean + mask email / IP / account ID
        │
 2 Rule module ─────── category, matched keywords, score
 3 Decision Tree ───── Normal/Suspicious + confidence
 4 Neural network ──── Normal/Suspicious + probability
        │
 5 Explanation ─────── matched words + top features + numeric reasons
 6 Response ────────── risk level + safe action + human-review flag
```

## Repository structure

```
.
├── notebooks/Capstone_Mini_AI_Cybersecurity_Assistant.ipynb   # executed notebook (Phases 1–8)
├── src/
│   ├── capstone_assistant.py        # same pipeline as a script
│   └── make_synthetic_data.py       # how the two synthetic CSVs were generated (seeded)
├── data/
│   ├── cyber_messages.csv           # supplied file 1: 31 messages
│   └── login_activity.csv           # supplied file 2: 151 login records
├── results/
│   ├── Capstone_Final_Results.csv   # final combined result table (5 scenarios, masked)
│   ├── login_activity_clean_masked.csv
│   ├── feature_importance.png       # feature-importance chart
│   ├── risk_category_chart.png      # risk / category chart
│   ├── nn_loss_curve.png            # neural-network loss per epoch
│   └── metrics.json
├── docs/
│   ├── report.md / report.docx      # 3-page report (workflow, observations, limits, privacy, conclusion)
│   ├── responsible_use_checklist.md # one-page responsible-use & human-review checklist
│   ├── contribution_statement.md    # individual contribution statement
│   └── viva_prep.md                 # short answers to both viva question banks
├── presentation/
│   ├── Capstone_Demo_Presentation.pptx   # five slides, 3-minute demo (speaker notes included)
│   └── build_deck.js
├── requirements.txt · LICENSE · .gitignore · README.md
```

## Run it

**Google Colab:** upload the notebook plus `data/cyber_messages.csv` and `data/login_activity.csv`, then *Runtime → Run all*. After pushing to GitHub you can open it with
`https://colab.research.google.com/github/<your-username>/<your-repo>/blob/main/notebooks/Capstone_Mini_AI_Cybersecurity_Assistant.ipynb`
(then *Share → Anyone with the link* for submission).

**Locally:**
```bash
pip install -r requirements.txt
python src/capstone_assistant.py        # run from the repo root; writes to results/
jupyter notebook notebooks/Capstone_Mini_AI_Cybersecurity_Assistant.ipynb
```

Use it on your own sample:
```python
cybersecurity_assistant('Urgent: click here to verify your password',
                        failed_logins=6, login_hour=2, new_device=1, download_mb=150,
                        ip_address='10.0.4.18', account_id='ACC-3099')
```

## Results

| Module | Test result |
|---|---|
| Rule detector | 100 % (30/30 messages) |
| Decision Tree (max_depth 3) | 93.33 % (42/45) – 1 false positive, 2 false negatives |
| Neural network 4-8-4-1 | 91.11 % (41/45) – test loss 0.325 |
| Tree ↔ network agreement | 88.9 % |

Top tree features: `new_device` (0.437), `download_mb` (0.324), `login_hour` (0.174), `failed_logins` (0.064).

| # | Scenario | Rule | Tree | NN | Risk | Human review |
|---|---|---|---|---|---|---|
| 1 | Normal message + normal login | Safe | Normal | Normal | Low | No |
| 2 | Urgent account-verification message | Phishing | Normal | Normal | Medium | Yes (modules disagree) |
| 3 | Repeated failed logins, new device | Safe | Suspicious | Suspicious | High | Yes (high risk) |
| 4 | Large download at unusual time | Safe | Suspicious | Suspicious | High | Yes (high risk, low confidence) |
| 5 | Borderline record | Safe | Normal | Suspicious | Medium | Yes (disagree, low confidence) |

![Risk and category chart](results/risk_category_chart.png)
![Feature importance](results/feature_importance.png)

The code seeds NumPy and TensorFlow, so reruns on the same setup reproduce these numbers; small differences are possible on other hardware/TensorFlow versions.

## Privacy and responsible use

E-mail → `<EMAIL>`, IP → `192.168.xxx.xxx`, account → `ACC-***02`. Masking happens before display/export; saved CSVs and charts contain masked identifiers only. Human review is required for High risk, module disagreement or confidence < 0.70. See `docs/responsible_use_checklist.md`.

## Limitations

Small synthetic data (optimistic accuracy) · keyword rules miss synonyms and new wording · numeric reasons use fixed thresholds separate from the models · the neural network is hard to explain · message and login are analysed independently · not for real security decisions.
