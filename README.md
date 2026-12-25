# LAB 20 — مختبر هندسة الاتصالات والهوائيات | Telecommunications & Antenna Engineering Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · **المطور مرتضى / Developer Mortada**

- ▶️ المعاينة الحية | Live preview: https://murtaza-omr.github.io/lab-telecom-antennas/
- 🧪 المنصة الموحدة | Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- 🏠 منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/
- 📦 المستودع | Repository: https://github.com/Murtaza-omr/lab-telecom-antennas

## الفكرة | The idea

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / English LTR) بحسابات حقيقية في المتصفح،
بلوحة تحكم حية من 14 مؤشراً ومساعد **صابونة AI** يجيب عن بياناتك الحية محلياً
والأسئلة العامة عبر خدمة صابونة — بلا أي حقل مفتاح API.

An interactive bilingual university lab (Arabic RTL / English LTR) with real
in-browser calculations, a live 14-indicator dashboard and the **Sabouna AI**
assistant answering live-data questions locally and general questions via the
Sabouna service — with no API-key field anywhere.

## الوحدات | Modules

1. **ميزانية رابط فرايس** — FSPL وEIRP وقدرة مستلمة وضوضاء kTB+NF وSNR
   وهامش رابط وأقصى مدى بعكس FSPL.
   *Friis link budget — FSPL, EIRP, received power, kTB+NF noise, SNR,
   link margin and maximum range by inverting FSPL.*
2. **الهوائيات** — λ وثنائي/أحادي قطب (تقريبي موسوم)، طبق مكافئ وعرض حزمة
   تقريبي موسوم، رقعة تقريبية موسومة، فتحة فعالة، استقطاب cos²θ، نمط إشعاع.
   *Antennas — λ, dipole/monopole (labelled approx.), dish gain and labelled
   approx. beamwidth, labelled approx. patch, effective aperture,
   cos²θ polarization, radiation pattern.*
3. **التعديل وBER** — BPSK/QPSK/16-QAM/64-QAM بصيغ erfc تقريبية موسومة،
   Eb/N0 مطلوب بالتنصيف، كفاءة طيفية، سعة وحد شانون.
   *Modulation & BER — labelled approximate erfc formulas, required Eb/N0 by
   bisection, spectral efficiency, Shannon capacity and limit.*
4. **القناة والانتشار** — لوغاريتمي المسافة، هاتا حضري بحدود صلاحية موسومة،
   انقطاع رايلي، دوبلر وزمن تماسك تقريبي موسوم.
   *Channel & propagation — log-distance, urban Hata with labelled validity
   ranges, Rayleigh outage, Doppler and labelled approx. coherence time.*
5. **خط النقل** — Γ مركّب وVSWR وخسارة عدم مطابقة وقدرة منعكسة/مقبولة
   ومعاوقة دخل خط بلا فقد.
   *Transmission line — complex Γ, VSWR, mismatch loss, reflected/accepted
   power and lossless input impedance.*
6. **CSV** — قياسات `distance_m,rssi_dbm` لانحدار أسّ خسارة المسار n ومرجع
   1م وRMSE وR²؛ عيّنة اصطناعية موسومة.
   *CSV — `distance_m,rssi_dbm` regression for path-loss exponent n, 1 m
   reference, RMSE and R²; labelled synthetic sample.*

تصدير النتائج CSV/JSON (منظّف من حقن الصيغ). النماذج التقريبية موسومة وحدودها
موثقة داخل المختبر — تعليمي فقط، ليس تصميم رابط معتمداً ولا قياسات حقيقية؛
القياس الوحيد هو CSV الذي تستورده أنت.
Results export to CSV/JSON (formula-injection sanitised). Approximate models
are labelled with documented limits inside the lab — teaching only, not a
certified link design or real measurements; the only measurement is a CSV
you import.

## طريقة الاستخدام | How to use

1. افتح المعاينة وابدأ من لوحة التحكم (14 مؤشراً حياً).
   Open the preview and start at the dashboard (14 live indicators).
2. غيّر قدرة الإرسال والتردد والمسافة وراقب هامش الرابط وأقصى مدى.
   Change transmit power, frequency and distance; watch margin and range.
3. جرّب الطبق والاستقطاب ونمط الإشعاع، ثم بدّل التعديل وراقب BER وشانون.
   Try the dish, polarization and pattern, then switch modulation for BER/Shannon.
4. حرّك الانتشار وهاتا ورايلي والدوبلر، وطابِق الحمل لخفض VSWR.
   Move propagation, Hata, Rayleigh and Doppler; match the load to lower VSWR.
5. استورد CSV قياسات RSSI، وصدّر النتائج، واسأل صابونة AI عن بياناتك.
   Import an RSSI CSV, export results, and ask Sabouna AI about your data.

## الاعتماد والتواصل | Credit & contact

المطور مرتضى / Developer Mortada · Developer: MURTAZA

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

MIT License — see [LICENSE](LICENSE). References and model limits:
[docs/SCIENTIFIC_REFERENCES.md](docs/SCIENTIFIC_REFERENCES.md).
