# Welcome to the CRUK City of London Centre Datathon 2025 wiki!

- [Welcome to the datathon25 wiki!](#welcome-to-the-datathon25-wiki-)
  * [Getting started](#getting-started)
  * [Instructions for Using the HPCC Cluster in the Hackathon](#instructions-for-using-the-hpcc-cluster-in-the-hackathon)
    + [Develop Locally, Test and Execute Using the Cluster](#develop-locally--test-and-execute-using-the-cluster)
    + [Develop, Test, and Execute Using Interactive Sessions](#develop--test--and-execute-using-interactive-sessions)
  * [Datasets](#datasets)
  * [Using Python and R](#using-python-and-r)
  * [Using Virtual Environments and Images](#using-virtual-environments-and-images)

## Getting started


**Start by logging in the cluster and updating the password:**


In order to change the password of the datathon accounts the end users should log on to tails.cs.ucl.ac.uk:

`ssh <USERNAME>@tails.cs.ucl.ac.uk`

e.g.

`ssh dthon1@tails.cs.ucl.ac.uk`

and run the command

`passwd`

you will be prompted for your old password followed by the new password twice.

**You should then log on to one of the login nodes**

if within UCL network:

`ssh <USERNAME>@gamble.cs.ucl.ac.uk`

outside UCL network:

```
ssh -J <USERNAME>@tails.cs.ucl.ac.uk <USERNAME>@gamble.cs.ucl.ac.uk
```

 and run the command

`/share/apps/changepassword/change-password`

You will be prompted for the old password (meaning the original password, not the new one you have just set on `tails`) twice. This will be followed by the request for the new password twice.

Please do this as soon as possible, as changes will take some time to propagate

Please use datathon accounts and not any of your previous cluster accounts for the datathon related work.

If you use your previous account, remember to add the following directive to each job submission script:

`#$ -P dthonprj25`

## Instructions for Using the HPCC Cluster in the Hackathon

For introduction to the cluster [click here](https://github.com/McGranahanLab/datathon25/blob/main/instructions/cluster_induction_slides.pdf)

The computing cluster is optimised for running finalised code efficiently, rather than for prototyping and data exploration. However, interactive sessions are available for users who wish to develop and test their code directly on the cluster. Below, we outline two recommended workflows:

### Develop Locally, Test and Execute Using the Cluster
This approach allows you to work on your code locally on your laptop and use the cluster for testing and running your finalised code.
**Steps:**
1. Set Up a Git Repository:
* Go to [GitHub.com](http://github.com) and create a new GitHub repository following [these instructions](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository): 
* On the cluster, navigate to your datathon folder:
`cd /SAN/colcc/datathon25/teams/team0`
* Create a new Git repository:
`git init`
* Add a remote origin to your repository
`git remote add origin <your-repo-URL>`
* Clone the repository onto your laptop via the command line in your preferred directory:
`git clone <your-repo-URL>`
This creates a local copy of your repository where you can develop your code.
2. Download and Prepare Data Locally:
Copy the dataset from the cluster to your laptop, for example by using rsync or scp:

`rsync -avh <USERNAME>@gamble.cs.ucl.ac.uk:/path/to/dataset /path/to/local/folder`

`scp <USERNAME>@gamble.cs.ucl.ac.uk:/path/to/dataset /path/to/local/folder`


* If the dataset is large, use a small subset for development.
3. Develop and Test Locally:
* Use your preferred tools (e.g., Python, R, Jupyter Notebook) to develop and prototype your code.
* Run and debug your code on the small subset of data locally.
4. Sync Local Changes to the Cluster:
* Push your changes to the remote repository:
`git add .`
`git commit -m "Add local changes"`
`git push`
* On the cluster, pull the changes into your repository:
`git pull`
5. Test and Benchmark on the Cluster:
* Use an interactive session to test your code:
`qrsh -l tmem=14G,h_vmem=14G,h_rt=01:00:00`
* Run your code on a small subset of data to estimate its performance and resource requirements.
6. Submit the Final Job:
* Based on your test results, determine the necessary memory, CPU, and runtime.
* Submit your final job to the scheduler

**Advantages:**

* No need for constant connection to the cluster.
* Faster development and debugging on your local machine.

**Disadvantages:**

* Requires syncing code between local and remote machines.
* Ensuring consistency between local and cluster environments may be challenging (**but we will help with any issues!**).

### Develop, Test, and Execute Using Interactive Sessions

This approach involves performing all tasks directly on the cluster, using an interactive session.

**Steps:**
1. Request an Interactive Session:
* Request a long-duration session (e.g., 8 hours) with appropriate resources:

`qrsh -l tmem=14G,h_vmem=14G,h_rt=08:00:00`

2. Set Up Tunneling for VS Code:
* Follow [these instructions](https://github.com/McGranahanLab/datathon25/wiki/VS-code-tunneling) to configure tunnels for using your local VS Code to connect to the cluster. Only VS Code is supported for this setup.
* Once connected, edit and run your code directly on the cluster.
3. Develop, Test, and Benchmark:
* Develop and test your code using the provided interactive session.
* Benchmark your code using real or small datasets available on the cluster.
4. Submit the Final Job:
* Based on your test results, determine the necessary memory, CPU, and runtime.
* Submit your final job to the scheduler

**Advantages:**

* No need to sync code between local and remote systems.
* Ensures consistency in environments and software versions.

**Disadvantages:**

* Requires a stable and constant connection to the cluster.
* Commands might take longer due to cluster resource allocation.
* Additional tunneling setup is needed for using VS Code.




## Datasets
- Some datasets were already downloaded and are available at /SAN/colcc/datathon25/data/datasets
3CA: Curated Cancer Cell Atlas: https://www.weizmann.ac.il/sites/3CA/
TRACERx: https://www.nature.com/collections/haffgaicaf
TCGA: aggreagted mutation calls (https://www.synapse.org/Synapse:syn7214402/wiki/405297); copy number profiles (https://github.com/VanLoo-lab/ascat/tree/master/ReleasedData/TCGA_SNP6_hg19)
```
datathon25
├── data
│   └── datasets
|       ├── 3CA
│       ├── TCGA
│       │   ├── aggregated_mutation_calls
│       │   └── copy_numbers
│       └── TRACERx
│           ├── expression
│           ├── metastasis
│           └── primary
```

README files contain information about the data source.

- You can download additional datasets or ask us to help you with download. Always ask if your dataset is above 5GB.
- For additional TCGA data, please create a manifest file at (GDC portal )[https://portal.gdc.cancer.gov/analysis_page?app=Downloads] and share it with us
- [CPTAC](https://proteomics.cancer.gov/programs/cptac) data is available via [python API](https://github.com/PayneLab/cptac/tree/master). To use it, install cptac module:

Source python:
```
source /share/apps/source_files/python/python-3.10.0.source
```
Install python module with --user flag:
```
pip3 install --user cptac
```

Follow official cptac module tutorials at https://github.com/PayneLab/CPTAC?tab=readme-ov-file#tutorials

Datasets accessed via this API are downloaded to your home directory which has 50GB limit. To avoid this limitation, you can create a virtual environment first, in your datathon directory:

`cd  /SAN/colcc/datathon25/teams/team`

Create the virtual environment:

`python –m venv <virtual-environment-name>`

Activate the virtual environment:

`source <virtual-environment-name>/bin/activate`

Install cptac:
`pip3 install cptac`


## Using Python and R
### Python
1. Source the desired version of python with:
```
source /share/apps/source_files/python/python-3.10.0.source
```
You can list available versions with:
```
ls /share/apps/source_files/python/
```
2. To install new modules, use --user flag. This will install the module in your home directory (/home/USERNAME/.local/lib/python3.XX/site-packages)


`pip3 install --user cptac`


### R

1. Source the desired version of R with:

`source /share/apps/source_files/R/R-4.3.2.source`

You can list available versions with:

`ls /share/apps/source_files/R/`

2. To install the libraries

`install.packages("package_name", lib = Sys.getenv("R_LIBS_USER"))`

## Using Virtual Environments and Images

1. Venv:

Create the virtual environment:

`python –m venv <virtual-environment-name>`

Activate the virtual environment:

`source <virtual-environment-name>/bin/activate`

Deactivate the virtual environment:

`deactivate`

2. Conda

We strongly suggest to use venv. 
However, conda is also available, but it might not work well. To use conda, source it:

`source /share/apps/anaconda3-2022-5/bin/activate`

Follow conda tutorial to create environments:
https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html

3. Singularity

Singularity can be used to handle both Docker and Singularity images - Docker is not available. 
Singularity can accessed with:
`singularity`
E.g.
`singularity shell my_image.sif`
