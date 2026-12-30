# SergioFDataScience
Mis ejercicios de la uni de la asignatura DataScience


### ENHACEMENTS AND IMPROVEMENTS:

Improve the model

Validate on multiple days with time-based splits or rolling backtests. The current random split is from one day, so the reported test results don’t show how well the model will work on future days or seasons.
Move station target encoding inside each cross-validation fold. The notebook notes that computing it before CV makes the CV scores optimistic.
Calibrate probabilities on separate, future-dated data before treating a score as a real-world probability. With the current Random Forest, the 0.50 threshold flags 33.3% of trips but precision is only 10.3%; at 0.58, precision is 12.6% and recall falls to 34%. Neither threshold is automatically a good operational cutoff.
For van decisions, add a station-level inventory/demand forecast: expected arrivals and departures by station and time window, current bike/dock capacity, and ideally weather and calendar features. Evaluate ranking metrics such as precision/lift among the top alerts, not just overall ROC-AUC.



A practical decision logic

Score each departure with a validated, calibrated P(trip > 30 min).
Translate that into expected station impact: combine the score with current inventory and forecast demand. A high-risk trip matters more operationally when it could leave an origin below its reserve or delay a bike needed at a destination.
Create an operations alert only when both the risk and projected shortage are material; otherwise monitor or use a low-cost rider message.
Rank eligible station/time-window alerts by expected shortage prevented per unit of van time, then build routes subject to the six-van, operator, travel-time, and capacity constraints. Re-score as inventory and trip activity change.
