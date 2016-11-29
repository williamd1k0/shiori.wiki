## Installation

1. Install **Python 3.5+**.
 * Download from https://www.python.org/downloads/release/python-352/

2. Install Python dependencies using **pip**.
 * You can install using req file: `pip install -r requirements.txt`

3. Create all configuration files.
 * Create a `configs.yml` for general configs (check a sample [here](https://github.com/williamd1k0/shiori/blob/master/config_sample.yml))
 * Create data files for plugins (check each plugin reqs)

4. Save all configs in a subfolder or a remote "public" folder (like a private gist).

5. Execute the `main.py` script passing the specifc arguments.
 * `-d/-data <data-path>`: path for data/config files (required).
 * `-r/--remote`: Enable remote data load.
 * `-u/--url-prefix <remote-url-prefix>`: Prefix for all data download. If you use gist, the prefix will be `https://gist.github.com/user/gistcode/raw`.

6. Check your Discord server for testing.