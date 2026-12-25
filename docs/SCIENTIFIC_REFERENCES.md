# Scientific references & model limits — LAB 20

Developer: MURTAZA · المطور مرتضى / Developer Mortada

## References
- Friis, H. T. (1946). A note on a simple transmission formula. *Proc. IRE*.
- Balanis, C. A. *Antenna Theory: Analysis and Design* — dipole/monopole,
  parabolic reflector, microstrip patch, effective aperture, polarization.
- Rappaport, T. S. *Wireless Communications: Principles and Practice* —
  log-distance path loss, Hata model, Rayleigh fading, Doppler/coherence.
- Hata, M. (1980). Empirical formula for propagation loss in land mobile
  radio services. *IEEE Trans. Vehicular Technology*.
- Proakis, J. G. & Salehi, M. *Digital Communications* — AWGN BER for
  BPSK/QPSK/M-QAM (Gray mapping approximations).
- Shannon, C. E. (1948). A mathematical theory of communication.
- Pozar, D. M. *Microwave Engineering* — reflection coefficient, VSWR,
  mismatch loss, lossless-line input impedance.
- Abramowitz & Stegun, *Handbook of Mathematical Functions*, §7.1.26 —
  erfc rational approximation used for BER.

## Model limits (labelled in the lab)
- Link budget: ideal free space; no obstacles, reflections or atmospheric
  absorption beyond the user-entered miscellaneous loss.
- Dipole/monopole gains (2.15 / 5.15 dBi) are theoretical reference values,
  not measurements; lengths use a labelled approximate shortening factor.
- Dish beamwidth uses the labelled approximation 70λ/D (taper-dependent).
- Patch dimensions use standard approximate empirical formulas.
- BER formulas are labelled approximations for uncoded AWGN with Gray
  mapping; no fading, synchronisation or implementation loss.
- Hata urban model is empirical, roughly valid for f = 150–1500 MHz,
  hb = 30–200 m, hm = 1–10 m, d = 1–20 km (small/medium city); the lab
  warns outside this range.
- Coherence time uses the labelled Clarke approximation 0.423/fd.
- Transmission line is ideal and lossless (no dispersion or losses).
- The built-in RSSI sample is labelled synthetic; the only real measurement
  is a CSV the user imports.

Teaching only — not a certified link design.
