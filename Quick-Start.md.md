
# Quick Start

1. Copy and edit the configuration template:
```bash
cp config_template.toml my_config.toml
# Edit my_config.toml with your data path and parameters
```

2. Run the analysis:
```bash
python main.py my_config.toml
```

Or import as a library:
```python
from dbl_pc_tso.analysis import run_analysis

run_analysis('my_config.toml')
```
