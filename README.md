# Grundlagen und Anwendungen der diskreten Fourier-Transformation (DFT)


## Getting Started

To get started from scratch, please follow the steps:

1. Check that you have `python` installed in your system. Open a terminal (*power shell* in Windows), and then type:

```
python --version
```

You should see something like `Python 3.6.9`. This tutorial was tested on `python == 3.10.12`. If you don't have python installed, visit [python.org](https://www.python.org/downloads/), and follow the instructions.

2. [Recommended] Create a virtual environment `virutalenv --python=python3 venv`, and activate it `source venv/local/bin/activate`.

3. Install *Jupyterlab* `pip install jupyterlab`.

4. Install all the required packages, e.g., by executing `pip install -r requirements`. 

5. Start jupyter with the command `jupyter-lab`.


-- OR --


1. Install **uv** (a fast Python package manager)

   ```bash
   # macOS / Linux
   curl -LsSf https://astral.sh/uv/install.sh | sh

   # Windows (PowerShell)
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

2. Install the dependencies using uv `uv sync --locked`

3. Start jupyter running `uv run jupyter notebook`
