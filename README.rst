FlareForge
==========

FlareForge creates optical lens flares in Adobe After Effects on Apple Silicon Macs.
The English user guide is in `docs/source/index.md <docs/source/index.md>`_.

Build the documentation locally with Python 3.13::

    python3.13 -m venv .venv
    .venv/bin/python -m pip install -r docs/requirements.txt
    .venv/bin/python -m sphinx -W -b html docs/source docs/_build/html

Open `docs/_build/html/index.html` to preview the guide.
