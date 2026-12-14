# bidmc05 | strategy: template | model: none

### ❤️ Cardiovascular Health
- ⚠️ **HRV_HRV_SDNN**: 9.03 ms, below reference range (>= 50 ms); reduced overall HRV. Low SDNN indicates reduced overall autonomic variability; associated with illness severity and adverse outcomes. [F13]
- ⚠️ **HRV_HRV_RMSSD**: 10.80 ms, below reference range (20-50 ms); reduced short-term (vagal) HRV. Low RMSSD suggests reduced parasympathetic modulation. (uncertain) [F14]
- ⚠️ **HRV_HRV_pNN50**: 0 %, below reference range (>= 5 %); low pNN50 (reduced vagal modulation). pNN50 below ~5% is common in older adults and in autonomic dysfunction. (uncertain) [F18]
- ⚠️ **ECG_qtc_interval_ms**: 230.85 ms: unreliable measurement (outside plausibility limits; not interpreted). [F10]
- ⚠️ **ECG_qt_interval_ms**: 196.00 ms: unreliable measurement (outside plausibility limits; not interpreted). [F9]

### 🫁 Respiratory Function
- ⚠️ **RESP_resp_rate_Bpm**: 11.51 breaths/min, below reference range (12-20 breaths/min); bradypnoea. Low respiratory rate; consider sedation, opioids or neurological depression. [F26]
- ⚠️ **ECG_edr_rate_Bpm**: 21.54 breaths/min, above reference range (12-20 breaths/min); tachypnoea (ECG-derived). High surrogate respiratory rate. (uncertain) [F11]

### 🩸 Vascular Health
- ⚠️ **PPG_pat_ms**: 484.00 ms, above reference range (150-250 ms); long pulse arrival time. Long PAT suggests slower propagation (more compliant arteries or lower blood pressure) and/or long pre-ejection period. (uncertain) [F23]
- ✅ **PPG_PR**: 98.20 bpm, within reference range (60-100 bpm). [F22]

### 🩺 Key Clinical Insights
- ⚠️ **Globally reduced HRV**: Both SDNN and RMSSD are reduced, indicating globally depressed heart rate variability, which is associated with illness severity. [P3]
- ⚠️ **Respiratory-rate discordance**: RESP-derived and ECG-derived respiratory rates differ by more than 5 breaths/min; the RESP-channel value is preferred and the surrogate is likely unreliable. [P2]
- ⚠️ **Absolute PAT caveat**: Pulse arrival time is above the 150-250 ms heuristic range; absolute bedside PAT includes device and pre-ejection delays, so this is uncertain and should not be read as definite arterial compliance. [P4]

### 📎 Evidence (verified facts)
| ID | Feature | Value | Reference | Status | Sources |
|---|---|---|---|---|---|
| F1 | ECG_HR_bpm | 98.20 bpm | 60-100 bpm | NORMAL | KLIGFIELD2007, NEWS2 |
| F2 | ECG_atrialSys_phase | 166.00 ms | 100-150 ms | HIGH | MAKOWSKI2021 |
| F3 | ECG_ventSys_phase | 151.00 ms | 250-350 ms | LOW | MAKOWSKI2021 |
| F4 | ECG_P_duration | 87.00 ms | 80-120 ms | NORMAL | KLIGFIELD2007, HANCOCK2009 |
| F5 | ECG_T_duration | 35.00 ms | 160-200 ms | UNRELIABLE | RAUTAHARJU2009 |
| F6 | ECG_pr_interval_ms | 160.00 ms | 120-200 ms | NORMAL | KLIGFIELD2007, HANCOCK2009 |
| F7 | ECG_st_interval_ms | 124.00 ms | 300-400 ms | LOW | RAUTAHARJU2009 |
| F8 | ECG_st_segment_ms | 87.50 ms | 80-120 ms | NORMAL | RAUTAHARJU2009 |
| F9 | ECG_qt_interval_ms | 196.00 ms | 350-450 ms | UNRELIABLE | RAUTAHARJU2009 |
| F10 | ECG_qtc_interval_ms | 230.85 ms | 350-450 ms | UNRELIABLE | RAUTAHARJU2009, DREW2010 |
| F11 | ECG_edr_rate_Bpm | 21.54 breaths/min | 12-20 breaths/min | HIGH | CHARLTON2018 |
| F12 | HRV_HRV_MeanNN | 611.56 ms | 600-1000 ms | NORMAL | TASKFORCE1996 |
| F13 | HRV_HRV_SDNN | 9.03 ms | >= 50 ms | LOW | TASKFORCE1996, NUNAN2010, SHAFFER2017 |
| F14 | HRV_HRV_RMSSD | 10.80 ms | 20-50 ms | LOW | NUNAN2010, SHAFFER2017 |
| F15 | HRV_HRV_LF | 0.0205 NeuroKit2 power units | no validated reference range | NO_REFERENCE | TASKFORCE1996, MAKOWSKI2021 |
| F16 | HRV_HRV_HF | 0.0207 NeuroKit2 power units | no validated reference range | NO_REFERENCE | TASKFORCE1996, MAKOWSKI2021 |
| F17 | HRV_HRV_LFHF | 0.99 ratio | 0.5-3.0 ratio | NORMAL | TASKFORCE1996, NUNAN2010, BILLMAN2013 |
| F18 | HRV_HRV_pNN50 | 0 % | >= 5 % | LOW | SHAFFER2017 |
| F19 | HRV_HRV_CSI | 1.34 dimensionless | no validated reference range | NO_REFERENCE | TOICHI1997 |
| F20 | HRV_HRV_CVI | 3.10 dimensionless | no validated reference range | NO_REFERENCE | TOICHI1997 |
| F21 | HRV_HRV_MSEn | 1.30 dimensionless | no validated reference range | NO_REFERENCE | COSTA2002 |
| F22 | PPG_PR | 98.20 bpm | 60-100 bpm | NORMAL | ALLEN2007 |
| F23 | PPG_pat_ms | 484.00 ms | 150-250 ms | HIGH | MUKKAMALA2015 |
| F24 | PPG_DN_exists | 0 binary | no validated reference range | NO_REFERENCE | ELGENDI2012 |
| F25 | PPG_A_AC | 0.24 a.u. | no validated reference range | NO_REFERENCE | ALLEN2007 |
| F26 | RESP_resp_rate_Bpm | 11.51 breaths/min | 12-20 breaths/min | LOW | CRETIKOS2008, NEWS2 |
| F27 | RESP_insp_time | 2.23 s | no validated reference range | NO_REFERENCE | CHARLTON2018 |
| F28 | RESP_exp_time | 2.64 s | no validated reference range | NO_REFERENCE | CHARLTON2018 |
| P1 | ECG-PPG rate concordance | evidence F1, F22 | rule R_HR_PR_CONCORDANCE | normal | LICLIFFORD2012 |
| P2 | Respiratory-rate discordance | evidence F26, F11 | rule R_RESP_EDR_DISCORDANCE | caution | CHARLTON2018 |
| P3 | Globally reduced HRV | evidence F13, F14 | rule R_GLOBAL_LOW_HRV | concern | TASKFORCE1996, SHAFFER2017 |
| P4 | Absolute PAT caveat | evidence F23 | rule R_PAT_DEVICE_DELAY | caution | MUKKAMALA2015 |

References: [ALLEN2007] Allen J. Photoplethysmography and its application in clinical physiological measurement. Physiol Meas. 2007;28:R1-R39. [BILLMAN2013] Billman GE. The LF/HF ratio does not accurately measure cardiac sympatho-vagal balance. Front Physiol. 2013;4:26. [CHARLTON2018] Charlton PH, Birrenkott DA, Bonnici T, et al. Breathing rate estimation from the electrocardiogram and photoplethysmogram: a review. IEEE Rev Biomed Eng. 2018;11:2-20. [COSTA2002] Costa M, Goldberger AL, Peng CK. Multiscale entropy analysis of complex physiologic time series. Phys Rev Lett. 2002;89:068102. [CRETIKOS2008] Cretikos MA, Bellomo R, Hillman K, et al. Respiratory rate: the neglected vital sign. Med J Aust. 2008;188:657-659. [DREW2010] Drew BJ, Ackerman MJ, Funk M, et al. Prevention of torsade de pointes in hospital settings: a scientific statement from the AHA and ACCF. Circulation. 2010;121:1047-1060. [ELGENDI2012] Elgendi M. On the analysis of fingertip photoplethysmogram signals. Curr Cardiol Rev. 2012;8:14-25. [HANCOCK2009] Hancock EW, Deal BJ, Mirvis DM, et al. AHA/ACCF/HRS recommendations for the standardization and interpretation of the electrocardiogram: Part V. Circulation. 2009;119:e251-e261. [KLIGFIELD2007] Kligfield P, Gettes LS, Bailey JJ, et al. Recommendations for the standardization and interpretation of the electrocardiogram: Part I. Circulation. 2007;115:1306-1324. [LICLIFFORD2012] Li Q, Clifford GD. Signal quality and data fusion for false alarm reduction in the intensive care unit. J Electrocardiol. 2012;45:596-603. [MAKOWSKI2021] Makowski D, Pham T, Lau ZJ, et al. NeuroKit2: A Python toolbox for neurophysiological signal processing. Behav Res Methods. 2021;53:1689-1696. [MUKKAMALA2015] Mukkamala R, Hahn JO, Inan OT, et al. Toward ubiquitous blood pressure monitoring via pulse transit time: theory and practice. IEEE Trans Biomed Eng. 2015;62:1879-1901. [NEWS2] Royal College of Physicians. National Early Warning Score (NEWS) 2: Standardising the assessment of acute-illness severity in the NHS. London: RCP; 2017. [NUNAN2010] Nunan D, Sandercock GRH, Brodie DA. A quantitative systematic review of normal values for short-term heart rate variability in healthy adults. Pacing Clin Electrophysiol. 2010;33:1407-1417. [RAUTAHARJU2009] Rautaharju PM, Surawicz B, Gettes LS. AHA/ACCF/HRS recommendations for the standardization and interpretation of the electrocardiogram: Part IV: the ST segment, T and U waves, and the QT interval. Circulation. 2009;119:e241-e250. [SHAFFER2017] Shaffer F, Ginsberg JP. An overview of heart rate variability metrics and norms. Front Public Health. 2017;5:258. [TASKFORCE1996] Task Force of the ESC and NASPE. Heart rate variability: standards of measurement, physiological interpretation and clinical use. Circulation. 1996;93:1043-1065. [TOICHI1997] Toichi M, Sugiura T, Murai T, Sengoku A. A new method of assessing cardiac autonomic function and its comparison with spectral analysis and coefficient of variation of R-R interval. J Auton Nerv Syst. 1997;62:79-84.
