# bidmc05 | strategy: static | model: openai:gpt-4o-mini

### ❤️ Cardiovascular Health
- **ECG_HR_bpm**: 98.20 bpm (elevated vs typical resting range of ~60-100 bpm). Indicates tachycardia.
- **ECG_qtc_interval_ms**: 230.85 ms (prolonged vs typical range of ~350-450 ms). Suggests significant risk for arrhythmias.
- **HRV_HRV_SDNN**: 9.03 ms (decreased vs typical >50 ms). Indicates reduced autonomic variability, potentially reflecting stress or poor cardiovascular health.
- **HRV_HRV_pNN50**: 0% (decreased vs typical ~10-30%). Suggests low parasympathetic activity, indicating potential autonomic dysfunction.

### 🫁 Respiratory Function
- **RESP_resp_rate_Bpm**: 11.51 bpm (normal vs typical resting range of ~12-20 bpm). Indicates bradypnea, which may suggest respiratory distress.

### 🩸 Vascular Health
- **PPG_PR**: 98.20 bpm (elevated vs typical resting range of ~60-100 bpm). Consistent with tachycardia observed in ECG.
- **PPG_pat_ms**: 484.00 ms (elevated vs typical range of ~150-250 ms). Suggests increased arterial stiffness.

### 🩺 Key Clinical Insights
- ⚠️ **Tachycardia**: Elevated heart rate (98.20 bpm) and prolonged QTc (230.85 ms) indicate potential cardiac risk.
- ⚠️ **Reduced HRV**: Low SDNN (9.03 ms) and pNN50 (0%) suggest autonomic dysfunction, warranting further evaluation.
- ⚠️ **Respiratory Concerns**: Bradypnea (11.51 bpm) may indicate underlying respiratory issues.