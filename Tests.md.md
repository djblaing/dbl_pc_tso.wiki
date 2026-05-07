# Testing the Code


This is required as a part of the final project requirements for our class, and these tests are also example implementations of the pipeline

---
---


## 1. Simple sine wave test (python script)

This example uses a synthetic single sine wave with a good initial guess for the period. The amplitude is 100, the period is 1 day, the time coverage is around 2 days, and there is random gaussian noise at 5% of the modulation amplitude.

### Test directory
```
/tests/single_sine_wave
```

---

### Configuration file

Use the broadband configuration file for the most comprehensive functionality test:

```
single_sine_wave_config_broadband.toml
```

---

### Configuration details

Inside the `.toml` file:

- Uses a `.csv` file with synthetic data  
- Published period set to 1.1 (close to the true period, but not exact) and ephemeris set to `"none"`  
- Includes:
  - Broadband phase curve fit only
- Requires sufficiently large `n_trials` to ensure reliable optimization of initial parameters (`n_trials > 2000ish)  

---

### Run the script

From the directory `\tests\single_sine_wave`, run the following command:

```bash
python sample_run.py 1
```

---

### Expected results and interpretation

- The 'true' best model to reproduce the simulated signal would be model B, a first order Fourier series with the period fit as a free parameter. The code finds that this model is preferred, but you need to use a sufficient number of `n_trials` (>2000ish)
- NOTE: sometimes model B doesn't produce *the lowest* BIC, but it is very close to the minimum. In this case, when the two models produce essentially equivalent BIC, it is best practice to adopt the model with the least complexity.


--- 
---


## 2. [Simple sine wave test (command line run)](Tes

This example uses a synthetic single sine wave with a good initial guess for the period.

### Test directory
```
/tests/single_sine_wave
```

---

### Configuration file

Use the multi-mode configuration file for the most comprehensive functionality test:

```
single_sine_wave_config_multi_modes.toml
```

---

### Configuration details

Inside the `.toml` file:

- Uses an HDF5 file with synthetic data  
- Published period and ephemeris set to `"none"`  
- Includes:
  - Broadband phase curve  
  - 2 spectroscopic bins  
  - A molecular feature  
- Requires sufficiently large `n_trials` to ensure reliable optimization of initial parameters  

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

- Model B performs best for the broadband light curve  
  - Even with a small number of trials (e.g. `n_trials = 50`), it gives reasonable results  

- However, noise impacts the smaller wavelength bins more strongly  
  - Increasing `n_trials` improves robustness by better optimizing initial conditions, but sometimes the BIC is minimized for higher-order models, which are fitting noise (since we know the original simulated signal is a single sinusoid).
  - This is something to be aware of with data analysis - the BIC parameter isn't a perfect way to determine the best phase curve model, especially at low SNR
