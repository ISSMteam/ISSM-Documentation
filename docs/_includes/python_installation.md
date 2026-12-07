There are various methods for installing the required packages. The following is our suggestion (modify as needed):

- Download and install UV with,
```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```
Note that this will automatically add `. "$HOME/.local/bin/env"` to your shell configuration files, which will make the `uv` executable available on start of a new session.
- Install the latest version of Python with,
```sh
uv python install
```
- Create a Python virtual environment for ISSM and activate it with,
```sh
uv venv ${HOME}/.venv/ISSM
source ${HOME}/.venv/ISSM/bin/activate
```
You can create your virtual environment anywhere on disk that you have permission to write to. You will have to activate this virtual environment for each session that you want to run ISSM in. Alternatively, you can add the activation command to your shell configuration file.
- Use pip to install NumPy, SciPy, and dependencies,
```sh
uv pip install matplotlib netcdf4 nose numpy pyshp scipy setuptools wheel
```
- Alternatively, copy and paste the following to achieve all of the above,
```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
uv python install
uv venv ${HOME}/.venv/ISSM
source ${HOME}/.venv/ISSM/bin/activate
uv pip install matplotlib netcdf4 nose numpy pyshp scipy setuptools wheel
```

Sources:
- https://docs.astral.sh/uv/getting-started/installation/
- https://docs.astral.sh/uv/guides/install-python/
