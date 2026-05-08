
This example uses a synthetic single sine wave with no initial guess for the period. The amplitude is 100, the period is 1 day, the time coverage is around 2 days, and there is random gaussian noise at 5% of the modulation amplitude.

### Test directory
```
/tests/single_sine_wave
```

---

### Configuration file

Use the multi-mode configuration file for this comprehensive functionality test:

```
single_sine_wave_config_multi_modes.toml
```

---

### Configuration details

Inside the `.toml` config file:

- Uses an HDF5 file with synthetic data  
- Published period and ephemeris set to `"none"`  
- Includes:
  - Broadband phase curve  
  - 2 spectroscopic bins  
  - A molecular feature  
- Requires sufficiently large `n_trials` to ensure reliable optimization of initial parameters (>2000ish)

---

### Run command

From the package root directory, run:

```bash
python main.py /YOUR-PATH/DBL_PC_TSO_package/tests/single_sine_wave/single_sine_wave_config_multi_modes.toml 
```

---

### Expected results and interpretation

- Output figures and CSV table show that:
  - Models A, C, and F are not able to run 
  - This is expected because no published period is provided (`P_published = none`), so fixed-period models are not appropriate  

- Model B performs best for all bins including broadband (as expected)
  - for some bins, the BIC is negative, which is alright

- The heatmap shows the BIC for all bins for all models
<img width="620" height="264" alt="image" src="https://github.com/user-attachments/assets/9278aaae-ba96-4768-b81f-52929129e385" />

- Example 9-panel plot for the broadband phase curve
<img width="540" height="300" alt="image" src="https://github.com/user-attachments/assets/43ccd9d1-de41-4703-814c-7204aa4cc509" />

