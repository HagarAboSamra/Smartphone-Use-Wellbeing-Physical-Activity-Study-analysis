# Smartphone Use, Wellbeing & Physical Activity Study — Dashboard Summary

## Overview
This project examines the relationship between **smartphone use, psychological wellbeing, and physical activity** in **386 Chinese adolescents**, tracked over **6 months across 4 time points** (baseline, month 2, month 4, month 6 — 1,544 total observations). Participants were randomly split into a **control group (n=192)** and an **experimental group (n=194)** that received an intervention; data was collected across 12 clusters.

Raw survey and wearable data were cleaned, translated, and enriched in `data exploration.ipynb`, then exported to two dashboard-ready files and visualized in Power BI.

## Data & Files

| File | Description |
|---|---|
| `data.xlsx` | Original raw study data (local only, not in repo) |
| `data exploration.ipynb` | Preprocessing, EDA, and dashboard export pipeline |
| `dashboard_main.csv` | Primary dataset — 1,544 rows × 32 columns, one row per participant per time point |
| `dashboard_timeseries.csv` | Group-level (control vs. experimental) means by month, used for trend charts |

**Measures collected:** Smartphone Addiction Scale (SAS-SV), DASS-21 (depression, anxiety, stress, total distress), Rosenberg Self-Esteem, Self-Determination Theory (autonomy/competence/relatedness), WHO-5 Well-Being Index, Emotion Regulation Questionnaire, Child & Youth Resilience Measure, plus screen time, daily steps, calories burned, and BMI.

**Key preprocessing notes:**
- Categorical fields (gender, education, family income, etc.) translated from Chinese to English.
- `Family Income` given an `Income Sort Order` (1–6) for correct chart ordering.
- `DASS Severity` derived from total DASS-21 score: Normal (≤14), Mild–Moderate (15–28), Severe (>28).

**Sample-level averages:** Age 16.35, BMI 21.10, SAS-SV 33.09, Total DASS-21 Distress 28.79, Screen Time 231 min/day, Daily Steps 3,675.

---

## Dashboard Findings

### 1. The intervention appears to be working
Per `dashboard_timeseries.csv`, both groups started similarly at baseline, but diverged over time:
- **Experimental group:** SAS-SV (smartphone addiction) fell from 34.2 → 28.7, and DASS distress fell from 30.1 → 27.2, alongside higher daily steps at mid-study and follow-up.
- **Control group:** stayed relatively flat on both measures.

This strongly suggests the intervention reduced smartphone addiction and distress, and increased activity — the clearest causal signal in the whole dataset. It also explains why the **combined-sample** distress trend (visible in the dashboard) dips through month 4 then partially rebounds by month 6: it's an average of an improving experimental group and a flat control group, so the "relapse" may really be a plateauing/regression effect rather than a true reversal.

### 2. Income and mental health are correlated, but not linearly
- Well-being (WHO-5) rises with income overall, from ~46–48 in the 50K–200K brackets up to 73.2 for ≥500K.
- DASS subscales (stress, depression, anxiety) generally fall as income rises.
- **Exception:** the <50K group is not the worst off — it scores better than the 50K–200K "middle" bands, suggesting income alone doesn't drive distress; something else (academic pressure, parental time, expectations) is likely at play for middle-income families.

### 3. Smartphone addiction is the strongest single driver of distress
The scatter plot of distress vs. SAS-SV shows a clean, near-linear positive relationship — distress climbs from ~15–20 at low addiction scores to ~40–45 at high addiction scores. This relationship is cleaner and more consistent than the income relationship.

### 4. Most students are already in the "Severe" distress category
DASS severity breakdown: **70.7% Severe, 23.3% Mild, only 5.9% Normal** — this is a population-wide concern, not a niche one.

### 5. Screen time down, steps up, over the study period
Average screen time fell from 231 min (month 0) to 210 min (month 6); average steps rose from 3.4K to ~3.8–3.9K by month 2 and held steady. Steps and calories burned are positively correlated, and lower screen time tends to pair with higher steps.

---

## Conclusions
1. **The intervention works.** The experimental group shows real, sustained improvement in smartphone addiction and distress relative to the flat control group — this is the strongest evidence in the dataset for what to scale up.
2. **Smartphone/screen behavior is a more actionable lever than income.** It's directly modifiable and shows the cleanest relationship with distress.
3. **The middle-income band (50K–200K) is the highest-risk group**, not the lowest-income group — worth investigating (e.g., less parental oversight, more device access, academic pressure).
4. **The overall population is under significant strain** (70%+ Severe DASS), warranting a program-wide response.
5. **Physical activity is trending positively** and is naturally linked to reduced screen time — a lever that can be reinforced alongside the smartphone intervention.

---

## Recommendation
**Scale the intervention used with the experimental group**, since it's the only factor in the data with a demonstrated before/after improvement:

- **Roll out the intervention program more broadly** (beyond the 194-person experimental group), given its measurable reduction in both smartphone addiction and psychological distress over 6 months.
- **Pair it with explicit screen-time and step goals** (e.g., guided reduction toward <200 min/day screen time, ~4K+ daily steps), leveraging the natural inverse relationship already visible between the two.
- **Target the 50K–200K income band specifically** for additional counseling/support resources, since they show elevated distress despite not being the lowest-income group.
- **Build in a mid- and late-study booster** (check-ins around month 4–6) to sustain gains — the control group's flat trend suggests improvements don't happen without ongoing reinforcement.
- **Treat this as a population-level mental health initiative, not a niche one** — with over 70% of students in the "Severe" distress category, routine screening plus baseline wellbeing programming is warranted for the full student population, not just those who self-report problems.

*This is a data-driven summary; any mental-health intervention should be designed and reviewed with qualified school counselors/clinicians before rollout.*
