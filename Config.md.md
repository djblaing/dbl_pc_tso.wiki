
# Configuration

All settings are controlled via TOML configuration files. See `config_template.toml` for detailed documentation.

### Example Configurations

**Broadband fitting** (single wavelength):
```toml
[wavelength_binning]
mode = "broadband"
```

**5 evenly-spaced wavelength bins**:
```toml
[wavelength_binning]
mode = "n_bins"
n_bins = 5
wave_min = 4.5
wave_max = 5.0
```

**Custom wavelength regions**:
```toml
[wavelength_binning]
mode = "custom_regions"
regions = [["CO2_feature", 4.22, 4.27], ["CO2_shoulder", 4.05, 4.15]]
```

**System Parameters**:
```toml
P_published = 0.4 # days , or can be 'none'
t0_published = 59045.48 # MJD TDB in this case, or whatever time units the input array is in or 'none'
```

**Optimizing Initial Parameter Guesses**:
```toml
n_trials = 500 # increase this to do more tests to find the optimia
```

See `examples/` for more example configurations.