Detecting the Unseen
Statistical signal detection and Bayesian population inference using real Kepler exoplanet data.

Imran Bellioum | BSc Mathematics, Queen Mary University of London
Overview
How can we infer what exists when our observations are incomplete, noisy or unreliable?

This project investigates two related problems in exoplanet research: detecting weak transit signals in stellar light curves and estimating planetary populations after accounting for observational bias. The focus is on statistical uncertainty, rather than simply maximising detection rates.
Key findings
Transit detection
Across exploratory and disjoint validation cohorts, the study analysed 930 eligible Kepler light curves and 4,131 injected transit signals.
Independent validation (2,439 injections)	Standard BLS	Noise-adjusted BLS
Signals recovered	1,989	2,012
Recovery rate	81.55%	82.49%
Control alarm rate	7.75%	7.01%
The adjusted detection score improved recovery by 0.94 percentage points. However, the joint calibration-and-holdout 95% bootstrap interval (−1.76 to +20.05 percentage points) includes zero, so superiority was not established.
Bayesian population inference
Using published completeness and candidate reliability products for 53,172 stars and 114 planet candidates:
Model	Posterior median	Conditional 95% credible interval
Without reliability correction	0.704	0.521–0.975
With reliability correction	0.502	0.353–0.727
Accounting for candidate reliability reduced the estimated median occurrence rate by 28.7%. The parameter represents expected planets per star in the specified domain (50–400 day orbital periods, 0.75–2.5 Earth radii), not the probability of a star hosting a planet.
Methodology
- Signal detection: box least squares (BLS), approximate binned transit search and transit-scale correlated-noise adjustment.
- Validation: separate calibration and holdout stars, with matched synthetic transit injections into real light curves.
- Statistical inference: rank-based thresholds, 10,000 paired star-level bootstrap replicates and missing-data sensitivity analysis.
- Bayesian modelling: Poisson point-process likelihood, power-law population model, Gauss–Legendre quadrature and reliability imputation.
The short-period detection experiment and longer-period population model use different selection domains.
Running the code
The complete implementation is in [detecting_the_unseen.py](detecting_the_unseen.py). Python 3.11 or 3.12 is recommended.
python -m pip install numpy pandas scipy matplotlib
python detecting_the_unseen.py self-test
All six standalone engineering checks passed, covering planted-transit recovery, analytical integrals, calibration, bootstrap pairing and posterior sampling. These checks require no astronomical data.

To reproduce the saved empirical analysis, use the separate frozen research archive:
python detecting_the_unseen.py all --source /path/to/Detecting_the_Unseen --out local_replay
python detecting_the_unseen.py audit --source /path/to/Detecting_the_Unseen --out local_replay
The standalone implementation reproduced the recorded statistics, verified 932 light-curve hashes and matched 40,000 posterior draws. Raw inputs and individual outputs are retained separately pending reuse checks. This replay is not a new full-cohort experiment; exact remote re-acquisition is not assured. Astropy is an optional dependency for a fresh baseline BLS search.
Limitations
- Missing observations are not necessarily random, and control stars are not guaranteed to be planet-free.
- The adjusted score does not change the best-fit ephemeris. The evidence is inconclusive once calibration uncertainty is included.
- Population estimates are conditional on externally supplied completeness, reliability and model assumptions.
- The two analyses do not establish a new exoplanet discovery or improvement to NASA's official pipeline.
References and data
- NASA Exoplanet Archive — Kepler DR25.
- MAST — Kepler mission data.
- Kovács et al. (2002). A box-fitting algorithm in the search for periodic transits.
- Pont et al. (2006). The effect of red noise on planetary transit detection.
- Bryson et al. (2020). A probabilistic approach to Kepler completeness and reliability for exoplanet occurrence rates. Reference tutorial and completeness products.
- Christiansen et al. (2025). The NASA Exoplanet Archive and Exoplanet Follow-up Observing Program: Data, Tools, and Usage.
Data are credited to the Kepler mission, NASA Exoplanet Archive, MAST and original research teams.
Independent undergraduate research; not affiliated with NASA or peer-reviewed.
