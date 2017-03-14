# Installation

1. *pyMonteCarlo* requires Python 3.5. You can also install the newest 3.6 version.

   In the following line replace %python% by `py -3` under Windows and `python3` under Linux.

2. Clone repositories from GitHub

- `git clone https://github.com/openmicroanalysis/pyxray.git`
- `git clone https://github.com/drix00/pycasinotools.git`
- `git clone https://github.com/pymontecarlo/pymontecarlo.git`
- `git clone https://github.com/pymontecarlo/pymontecarlo-casino2.git`

3. Checkout *emas2017* branch

- Go to pymontecarlo directory and run `git checkout emas2017`
- Go to pymontecarlo-casino2 directory and run `git checkout emas2017` 

4. Using *pip* install the following dependencies

- `%python% -m pip install --upgrade setuptools pip`
- Go to pycasinotools directory and run `%python% -m pip install -e .`
- Go to pyxray directory and run `%python% -m pip install -e .[build]`
- Run `%python% -m pip install h5py==2.7.0rc2`
- Go to pymontecarlo directory and run `%python% -m pip install -e .[develop,doc]`

5. Build pyxray SQL database

- Go to pyxray directory and run `%python% setup.py build`

6. Make sure everything works by running the unit tests

- Go to pymontecarlo directory and run `%python% setup.py nosetests`

7. Configure for Casino 2

- Download [Casino 2.5.0](https://www.dropbox.com/s/2acsajs12l8kyd5/CASINO_v2.5.0.0.zip?dl=0)
- Unzip files

8. Configure pymontecarlo

- Run `%python% -m pymontecarlo --help`
- You should see the different options. For Casino 2 run
- `%python% -m pymontecarlo config casino2 --executable %path to wincasion.exe%`

9. Run example in `pymontecarlo/doc/example.py`

