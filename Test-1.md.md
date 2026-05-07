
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
- NOTE: models A, C, and F are bad fits because it assumes P_published (in the config file) is exactly correct, but it is not correct 


<img width="540" height="300" alt="image" src="https://github.com/user-attachments/assets/83987f5b-1da5-4f16-a934-0ea046790012" />
