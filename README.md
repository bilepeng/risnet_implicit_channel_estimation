# A Scalable Machine Learning Approach Enabled RIS Optimization with Implicit Channel Estimation

This repository is accompanying the paper "A Scalable Machine Learning Approach Enabled RIS Optimization with Implicit Channel Estimation" (Bile Peng, Vahid Jamali, and Eduard A. Jorswieck, 28th International Workshop on Smart Antennas 2025.


## File List

The following files are provided in this repository:

- `train.py`: Main file to train the model.
- `core.py`: Core classes of RISnet and data loader.
- `util.py`: Utility functions.

The data is available under https://drive.google.com/file/d/1cXh4ME7bmY7a7llOj4Np2qBakrI2eHwH/view?usp=sharing.
## Usage

Make sure that you have [Python3](https://www.python.org/downloads/) and all
necessary libraries installed on your machine.

Create a folder `data` and download files from https://drive.google.com/file/d/1cXh4ME7bmY7a7llOj4Np2qBakrI2eHwH/view
and put them in the folder.

Create a folder `results`, where the training and testing results will be saved.

Run `python train.py` with the following arguments to train the model:

You need Tensorboard to illustrate the results.


## Acknowledgements

This research was supported by the Federal Ministry of Education and Research
Germany (BMBF) as part of the 6G Research and Innovation Cluster (6G-RIC) under
Grant 16KISK031 and German Research Foundation as part of ML4RIS project (566937681).


## License and Referencing
This program is licensed under the GPLv3 license. If you in any way use this
code for research that results in publications, please cite our original
article listed above.
