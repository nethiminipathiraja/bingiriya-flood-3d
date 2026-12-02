# Bingiriya 3D flood map

Interactive 3D map (`index.html`) and 2D map (`map2d.html`) of model-predicted household flood depth (cm above floor) after cyclone Ditwah, Bingiriya DS, Sri Lanka.
Part of an MSc thesis on spatial flood-hazard modelling.

**Research prototype - not a hazard map for decisions.**

- Random forest on terrain (FABDEM) and water-distance features, trained on 80 surveyed households.
- Random train/test splits: R² ≈ 0.5, MAE ≈ 30 cm. Much lower for unseen areas.
- Predictions are shown only within 2.5 km of the Deduru Oya (the surveyed zone); the rest is greyed out.
- Colours show what a *house* at that spot would likely have had above its floor, not the water level over open ground.
- Household points can be toggled on the map. Their positions are deliberately shifted by up to 150 m (respondent privacy); no survey records other than observed depth and the model's cross-validated prediction are published.
