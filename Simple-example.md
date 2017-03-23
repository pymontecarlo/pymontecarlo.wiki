# Installation

1. *pyMonteCarlo* requires Python 3.5. You can also install the newest 3.6 version.

2. Clone repositories from GitHub. All currently supported subprojects are now in a single project.

- `git clone --recursive https://github.com/pymontecarlo/pymontecarlo-all.git`

  Note: To pull all repositories at once, use: `git submodule update --recursive --remote`

3. Create a [virtual environment](https://packaging.python.org/installing/#creating-virtual-environments)

- Under Windows: `py -3 -m venv env_pymontecarlo`
- Under Linux: `python3 -m venv env_pymontecarlo`

4. Activate the environment. This is required everything you will want to run/work on pyMonteCarlo.

- Under Windows: `env_pymontecarlo\Scripts\activate.bat`
- Under Linux: `source env_pymontecarlo/bin/activate`

   Now you can simply type `python` and it will automatically use proper interpreter. Typing `pip` will only install packaged inside the virtual environment. To deactivate the virtual environment, type `deactivate`

5. Using *pip* install the following dependencies

- `pip install --upgrade setuptools pip`
- `pip install h5py==2.7.0rc2`
- `pip install -e pymontecarlo-all/pyxray[build]`
- `pip install -e pymontecarlo-all/pycasinotools`
- `pip install -e pymontecarlo-all/pymontecarlo[develop]`
- `pip install -e pymontecarlo-all/pymontecarlo-casino2[develop]`

6. Build pyxray SQL database

- Go to pyxray directory (pymontecarlo-all/pyxray) and run `python setup.py build`

7. Make sure everything works by running the unit tests

- Go to pymontecarlo directory (pymontecarlo-all/pymontecarlo) and run `python setup.py nosetests`

8. Configure for Casino 2

- Under Windows: Download [Casino 2.4.8 + batch](https://www.dropbox.com/s/gm72m8g6ryxypjr/casino2_batch.zip?dl=0) and unzip files
- Under Linux (Debian): Download [Casino 2.4.8 + batch](https://www.dropbox.com/s/hdxn7pozqlc36od/casino2_2.4.8.-1_amd64.deb?dl=0) and `sudo dpkg -i %path to deb%`

9. Configure pymontecarlo

- Run `python -m pymontecarlo --programs`
- You should see the different options. For Casino 2 run
- Under Windows: `python -m pymontecarlo config casino2 --executable %path to wincasion.exe%`
- Under Linux: `python -m pymontecarlo config casino2 --executable /usr/bin/casino2`

10. Run example in `pymontecarlo/doc/example.py`

