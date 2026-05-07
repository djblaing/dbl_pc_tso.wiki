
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
regions = [
    ["CO2_feature", 4.50, 4.60],
    ["CO2_shoulder", 4.60, 4.75],
    ["continuum_ref", 4.75, 4.90],
]
```

See `examples/` for more example configurations.