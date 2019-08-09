Some tips for those who are interested in developing the package:

1. If you want to add another data type (other than sentinel TopsStack), it should be defined as a new workflow in [Process raw data](https://github.com/geodesymiami/rsmas_insar/wiki/Process-raw-data). Default values would be added to template as a separate section with the specific data name and prefixes. for example `stripmap`

2. Other softwares can also be implemented in [Process raw data](https://github.com/geodesymiami/rsmas_insar/wiki/Process-raw-data) step. As the MintPy is able to process different formats including ROIPAC, GAMMA and ISCE (more information on https://github.com/insarlab/MintPy). 