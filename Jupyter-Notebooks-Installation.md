## Installation process to run the Jupyter Notebooks

To be able to execute the jupyter notebooks located in the _tsid/exercizes/notebooks_ you should follow these steps.



1. Install the robotpkg binaries which are needed for the exercices:

       sudo apt-get install robotpkg-sot-talos robotpkg-talos-dev

       sudo apt-get install robotpkg-py27-qt4-gepetto-viewer-corba

       sudo apt-get install robotpkg-omniorbpy=3.1r3

### Alternative to install jupyter

 2) Use `pip install jupyter` (but be carefull it may broke your environment)

OR

 2) Configure a specific environment with [virtualenv](https://virtualenv.pypa.io/en/stable/):

    * In the directory containing the jupyter notebooks, download the _virtualenv_ source, extract and install it:

       ```
       curl --location --output virtualenv-master.tar.gz https://github.com/pypa/virtualenv/tarball/master
       tar xvfz virtualenv-master.tar.gz 
       cd pypa-virtualenv-master
       python virtualenv.py myVE
       ```


    * Then activate your environment:

           source myVE/bin/activate

    * And install the needed python packages:

           pip install jupyter numpy matplotlib


3) Source your terminal with the use of this [script](https://wiki.laas.fr/robots/Pyrene/setup-opt-robotpkg) to setup your environment variables to find the _openrobots_ installation

4) Make sure you have placed the _plot_utils.py_ in the parent directory of the jupyter notebooks 

5) Start the notebook with the command:

       jupyter notebook

6) At the end if you have chosen to use _virtualenv_ you should deactivate your environment with the command:

       deactivate
