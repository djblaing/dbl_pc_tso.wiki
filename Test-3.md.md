
This example uses real JWST data, and it is set up to do multi-mode processing similar to [Test 2](Test-2.md)

### Test directory
```
/tests/ZTF0038
```

---

### Configuration file

Use the multi-mode configuration file for this comprehensive functionality test:

```
ZTF0038_config_multi_modes.toml
```

---

### Configuration details

Inside the `.toml` config file:

- Uses an HDF5 file with synthetic data  
- Published period and ephemeris from the published values (van Roestel et al. 2021)
- Includes:
  - Broadband phase curve  
  - 50 spectroscopic bins  
  - A molecular feature  
- Requires sufficiently large `n_trials` to ensure reliable optimization of initial parameters (>2000ish)

---

### Run command

From the package root directory, run:

```bash
python main.py /YOUR-PATH/DBL_PC_TSO_package/tests/ZTF0038/ZTF0038_config_multi_modes.toml 
```

---

### Expected results and interpretation

- Output figures and CSV table show that:
  - At shorter wavelengths, simpler models are preferred, and amplitudes are tiny (because the brown dwarf doesn't emit strongly in the shorter wavelengths)
- For wavelengths where the brown dwarf signal is strong, typically model C is the preferred model, which is the expected phase curve model for white dwarf-brown dwarf binaries (as being found for at least 3 of the 5 binaries in JWST program #43967
