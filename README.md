# wra-rf (wind-resource random-forest, 10 m → 100 m)

Reproducible core of the random-forest hub-height (100 m) wind-speed conversion
used in our paper "Simulation performance evaluation of meteorological large
models and its applicability to wind-resource assessment".

Five large weather models (FuXi, Pangu-Weather, SFNO/FCNv2, FengWu, Aurora)
output only ~10 m winds. This repo learns, **per sea region**, a random-forest
mapping from 15 atmospheric variables (incl. vertical structure, baroclinicity
and ETOPO1 terrain) to GFS 100 m wind (W100), then applies it to the models'
10 m fields on a **cross-seasonal held-out start date** (train: 2022-02-01 /
05-01 / 08-01; test: 2022-11-01).

## Expected results (validation targets)

| Sea region | Test-window R² | RMSE (m/s) | Bias (m/s) |
|---|---|---|---|
| Bo Hai   | 0.9247 | 1.069 | +0.28 |
| Huang Hai| 0.9589 | 0.761 | +0.24 |
| Dong Hai | 0.9838 | 0.426 | +0.08 |
| Nan Hai  | 0.9595 | 0.974 | −0.17 |

(mean R² ≈ 0.957). RFE keeps 10 of 15 features; terrain (`elev`) is retained
in all four regions.

## Repository layout

```
rf_model/
  config.py      # start dates, sea boxes, variables, RF hyper-parameters
  data.py        # GFS reference (npz+meta.json), model zarr, ETOPO1 access
  features.py    # 15-feature construction + key-name mapping + "no-missing" check
  train.py       # sample construction (cap 150k, seed 42) + RFE + RF training
  apply.py       # model-side features from zarr -> W100 predictions
  metrics.py     # R2/RMSE/bias, Taylor stats (6-48h), power-law baseline, WPD/CV
  run_all.py     # end-to-end CLI
tests/test_smoke.py
data/README.md   # how to prepare the three data sources
```

## Data you need (NOT bundled; see `data/README.md`)

1. **GFS reference** per start date: `ref_gfs/<start>/{u10m,v10m,u100m,v100m,
   u1000,v1000,u925,v925,u850,v850,t850,t925,t1000,z1000}.npz` (61×721×nlon),
   plus `meta.json` (lat/lon boxes) — produced with earth2studio GFS fetch.
2. **Model outputs** per `<start>/<model>/` (zarr, 60 steps) for the five models.
3. **ETOPO1** per sea box: `terrain/etopo1_<region>.npz` (0.25° resampled, incl. bathymetry).

## Install & run

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt

python -m rf_model.run_all \
    --ref-dir ./wra_results/ref_gfs \
    --out-dir ./wra_results/model_out \
    --terrain ./wra_results/terrain \
    --results ./wra_results
```

Outputs: `rf_models_B.joblib`, `rf_cache_B.npz`, `res_B.joblib`,
`rf_r2_table_B.csv`, plus Taylor / power-law / WPD-CV figures under `--results`.

## Hyper-parameters (as used in the paper)

RF 300 trees, `min_samples_leaf=200`, `random_state=42`;
RFE screening model 150 trees, keep 10 of 15 features;
training cap 150 000 samples/region (seed 42);
power-law baseline: α = 0.143 (fixed) and per-region empirical α (GFS train windows, no leakage).

## License

MIT (code). See `LICENSE`.
