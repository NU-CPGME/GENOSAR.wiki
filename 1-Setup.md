# GENOSAR Analysis - Environment Setup
*Version: 2026-10-21.1*

Steps to obtain data and software and set up the conda environments and environmental variables. 

 ## 1. Install [Mamba](https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html)

* *Option A* (fresh install): Install mamba from [Miniforge](https://github.com/conda-forge/miniforge#unix-like-platforms-macos-linux--wsl)
* *Option B* (fresh install): Install [Micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html)
* *Option C* (Conda already installed): Install mamba in the base environment:
    ```Shell
    conda install -n base -c conda-forge mamba
    ```
* *Option D* (Conda already installed): Update to the newest version of Conda or install [conda-libmamba-solver](https://github.com/conda/conda-libmamba-solver) in your base environment:
    ```Shell
    conda install -n base conda-forge::conda-libmamba-solver
    ``` 

## 2. Set up [bioconda](https://bioconda.github.io/)
    
```Shell
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

## 3. Install git

This is probably already installed on your system (type `git` in your terminal to check). If not, you can install in your conda base environment using `conda install -n base main::git` or directly on your system by following these [installation instructions](https://git-scm.com/install/).

## 4. Download the GENOSAR GitHub repository
    
```Shell
git clone https://github.com/NU-CPGME/GENOSAR
cd GENOSAR
```

## 5. Set environment variables

The variable `shellname` will be "zsh" on MacOS systems and "bash" on most Linux systems.

```Shell
shellname=$( echo $0 | perl -pe "s/^-//" )

echo "export gsar_dir=$( realpath . )" >> ~/.${shellname}rc
echo "export gsar_threads=$( nproc --all )" >> ~/.${shellname}rc

source ~/.${shellname}rc
```

> [!NOTE]
> The commands above set the number of threads to the maximum number available on your system by default. If you would like to use fewer threads in the analyses, change the value of `gsar_threads` above from `$( nproc --all )` to the maximum number of threads to be used. For example `gsar_threads=8`. Or edit the .bashrc  or .zshrc file using nano or another text editor.

# 6. Install the conda environments

```Shell
mamba env create -y -f ${gsar_dir}/conda_environments/genosar_pt1_environment.yaml
mamba env create -y -f ${gsar_dir}/conda_environments/genosar_pt2_environment.yaml
```

## 7. Download the BUSCO and AMRFinder databases

The database is ~130 Mb. Downloading it now will prevent it having to be re-downloaded every time that BUSCO is run during the analysis steps. 

```Shell
cd ${gsar_dir}/databases
conda activate genosar_pt2_env
busco --download enterobacteriaceae_odb12
amrfinder -u
git clone https://bitbucket.org/genomicepidemiology/plasmidfinder_db.git
cd plasmidfinder_db
python3 INSTALL.py kma_index
conda deactivate
cd ../..
```


## Additional steps

If you followed the instructions above prior to **October 2026**, you will need to install PlasmidFinder into the conda environment spearately and downnload its database in the databases folder. 

```Shell
pwd=$(pwd)
cd ${gsar_dir}/databases
conda activate genosar_pt2_env
mamba install -y -c bioconda plasmidfinder=3.0.3
git clone https://bitbucket.org/genomicepidemiology/plasmidfinder_db.git
cd plasmidfinder_db
python3 INSTALL.py kma_index
cd $pwd
```