# Welcome to the CRUK City of London Centre Datathon 2025 wiki!

- [Welcome to the datathon25 wiki!](#welcome-to-the-datathon25-wiki-)
  * [Getting started](#getting-started)
  * [Rocket chat](#rocket-chat)
  * [Instructions for Using the HPCC Cluster in the Hackathon](#instructions-for-using-the-hpcc-cluster-in-the-hackathon)
    + [Develop Locally, Test and Execute Using the Cluster](##develop-locally--test-and-execute-using-the-cluster)
    + [Develop, Test, and Execute Using Interactive Sessions](##develop--test--and-execute-using-interactive-sessions)
  * [Datasets](#datasets)
  * [Using Python and R](#using-python-and-r)
  * [Using Virtual Environments and Images](#using-virtual-environments-and-images)
  * [Submitting jobs](#submitting-jobs)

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

`ssh <USERNAME>@pryor.cs.ucl.ac.uk`

outside UCL network:

```
ssh -J <USERNAME>@tails.cs.ucl.ac.uk <USERNAME>@pryor.cs.ucl.ac.uk
```

 and run the command

`/share/apps/changepassword/change-password`

You will be prompted for the old password (meaning the original password, not the new one you have just set on `tails`) twice. This will be followed by the request for the new password twice.

Please do this as soon as possible, as changes will take some time to propagate

Please use datathon accounts and not any of your previous cluster accounts for the datathon related work.

If you use your previous account, remember to add the following directive to each job submission script:

`#$ -P dthonprj25`

## Rocket chat
To log in to the Rocket Chat, please look for an email from www-ironside@cs.ucl.ac.uk.

The server URL is: 

https://rc.cs.ucl.ac.uk/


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

`rsync -avh <USERNAME>@pryor.cs.ucl.ac.uk:/path/to/dataset /path/to/local/folder`

`scp <USERNAME>@pryor.cs.ucl.ac.uk:/path/to/dataset /path/to/local/folder`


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
Some datasets were already downloaded and are available at /SAN/colcc/datathon25/data/datasets
* 3CA: Curated Cancer Cell Atlas: https://www.weizmann.ac.il/sites/3CA/
* TRACERx: https://www.nature.com/collections/haffgaicaf
* TCGA: aggreagted mutation calls (https://www.synapse.org/Synapse:syn7214402/wiki/405297); copy number profiles (https://github.com/VanLoo-lab/ascat/tree/master/ReleasedData/TCGA_SNP6_hg19)
* [CPTAC](https://proteomics.cancer.gov/programs/cptac) data is available via [python API](https://github.com/PayneLab/cptac/tree/master). To use it, [follow this instructions](accessing-cptac)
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
- For additional TCGA data, please create a manifest file at [GDC portal](https://portal.gdc.cancer.gov/analysis_page?app=Downloads) and share it with us if you need help with downloading.

## Accessing CPTAC

To access CPTAC data you can use python cptac module. Datasets accessed via this API are downloaded automatically and can be exported for use with other applications (e.g. R).

To install the module, navigate to your team directory:

`cd  /SAN/colcc/datathon25/teams/team`

Create the virtual environment:

`python –m venv <virtual-environment-name>`

Activate the virtual environment:

`source <virtual-environment-name>/bin/activate`

Install cptac:
`pip3 install cptac`

Follow official cptac module tutorials at https://github.com/PayneLab/CPTAC?tab=readme-ov-file#tutorials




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

## Submitting jobs



### Submitting a Job

To submit a job run the following command from a login node:

`$ qsub myJobScript.sh`

You will get confirmation that the job has been submitted successfully as well as the a job number e.g.

`Your job  1234567 ("MyTESTJOBNAME") has been submitted`

Once the job has been submitted you can get extra info about the job with:

`$ qstat -j <jobid>`

This will show you the status of the job.

`qstat` by itself will show you the status of your whole queue. A status of `r` indicates that the job is running, `qw` indicates the job is waiting to run and `Eqw` indicates an error.

Some example scripts are stored in: /share/apps/examples


### Job Script

A simple example of a job script along with an explanation can be seen below:

`#$ -l tmem=2G   #$ -l h_vmem=2G   #$ -l h_rt=1:0:0   #$ -S /bin/bash   #$ -j y   #$ -N MyTESTJOBNAME   hostname   date   sleep 20   date`

The #$ will be interpreted as command flags for the scheduler.  You must include at least the first 3 command flags in all of your scripts except if you are using Tensorflow or PyTorch.  Beneath the command flags should be your script.  The command flags  `-l tmem=2G` and `h_vmem=2G` are used to request RAM, you should amend the amount requested as appropriate.  `-l h_rt=x:x:x` is the requested run time of the job in the format hr:min:sec. If you exceed either `h_rt` or `h_vmem` your job will be stopped.

### Array Jobs

The scheduler will store the task number in an environmental variable called `$SGE_TASK_ID` you can use this to reference the data that you want to process. You can use this to make each task within an array job refer to different pieces of data.

For example:

`#$ -l tmem=2G   #$ -l h_vmem=2G   #$ -l h_rt=1:0:0   #$ -S /bin/bash   #$ -N MyTESTJOBNAME   #$ -t 1-1000   hostname   date   ~/programs/process_data.sh "~/data/mydata${SGE_TASK_ID}"   date`

This will submit an array job of 1000 tasks, and each task will run ~/programs/process\_data.sh, and process a different file.  i.e Task 1 will process ~/data/mydata1 and task2 will process ~/data/mydata2 etc.

You can also use `SGE_TASK_ID` to refer to lines in a file, say if you have a datapoint on each line.

This can be done in a few different ways, for example:

`sed -n ${SGE_TASK_ID}'{p;q}' input.data`

The `-n` flag suppresses the ‘normal’ output of `sed` with a `p` command, which is to print the file you give it. The `q` quits `sed` as soon as the specified line is reached, which minimises unnecessary processing of the input file.

or

`head -${SGE_TASK_ID} input.data | tail -1`

`head -N` prints the first N lines. `tail -N` prints the last N lines. In this case, you are running `tail -1` on a subset of the initial file (output of the `head` command), which has the Nth line as the final entry.

### SMP

SMP (Symmetric Multiprocessing) is a parallel environment for running multi-threaded jobs within a single node.  Before you request an SMP environment you should ensure that your code is capable of running multi-threaded.  To request an SMP environment use:

`#$ -pe smp 5`

Where 5 is the number of slots (amend this as needed)

You should always enable resource reservation on the job with

`#$ -R y`

This will stop smaller jobs from jumping ahead and causing the job to queue for longer.

### MPI

MPI (Message Passing Interface) is a parallel environment for running a multi-threaded job using the MPI protocol.  This is typically used for communicating between nodes but can be used within a node as well. You request an MPI environment with:

`#$ -pe mpi 100`

or

`#$ -pe mpirr 100`

where 100 is the number of slots (amend this as needed).  The mpi environment will try to keep the slots close together, spread across as few nodes as possible.  The mpirr environment will do the opposite and will try to allocate the slots as widely as possible across many nodes.  Generally the mpi environment works better in most scenarios.

As with SMP jobs you should enable resource reservation on the job with

`#$ -R y`