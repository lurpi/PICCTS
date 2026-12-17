# PICCTS
PICCTS (Python Interface Coupling generiC Transport and Speciation) is distributed under the Apache 2.0 -style license that can be found in the LICENSE file. By using, distributing, or contributing to this project, you agree to the terms and conditions of this license.

Three speciation solvers are currently coupled (PhreeqC, ORCHESTRA and xGEMS) with three transport solvers (COMSOL, PFLOTRAN, and a simple 1D transport code).

Please run first the test cases (CationExchange based on ex.11 of PhreeqC from Appelo and al. 2013, calciteDolomite from Azad et al. 2016, AldicarbInfiltration from comsol batch) depending on your speciation and transport solvers.


Do not hesitate to contact me ! (anatole.lafond [at] cea.fr)


Now available for testing purposes in an online Jupyter notebook (no log required):

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/lurpi/PICCTS/bind-pflotran?urlpath=%2Fdoc%2Ftree%2FREADME.md)

Testing jupyter with transport coupled [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/lurpi/PICCTS/bind-pflotran?urlpath=%2Fdoc%2Ftree%2Fhttps%3A%2F%2Fgithub.com%2Flurpi%2FPICCTS%2Fblob%2Fbind-pflotran%2FcalciteDolomite%2FPFLOTRAN_CalciteDolomite.ipynb)
