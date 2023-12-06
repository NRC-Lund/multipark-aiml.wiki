[DeepLabCut](https://deeplabcut.github.io/DeepLabCut/README.html) is a toolbox for markerless pose estimation of animals performing various behaviors. [LUNARC](https://www.lunarc.lu.se) is the Center for Scientific and Technical Computing at Lund University. It is a part of the National Academic Infrastructure for Supercomputing in Sweden ([NAISS](https://supr.naiss.se)). The LUNARC resource [COSMOS](https://www.lunarc.lu.se/systems/cosmos/) has several (very expensive) NVIDIA A100 GPU:s that are ideal for machine learning applications, such as DeepLabCut. A full guide for how to use COSMOS can be found [here](https://lunarc-documentation.readthedocs.io/en/latest/), and below is a more specific guide for how to use DeepLabCut on COSMOS.


## Getting access to LUNARC

All researchers at LU can apply to use LUNARC resources for free. However, the MultiPark AI/ML platform already has an active project that MultiPark researchers can join without writing their own application. You still have to jump through the following hoops, though:

- To get access to the LUNARC resource [COSMOS](https://www.lunarc.lu.se/systems/cosmos/), you need a LUNARC account. [Here is a guide](https://www.lunarc.lu.se/getting-access/how-to-get-access/) made by the Lunarc folks for setting up an account, and it consists of four steps:
    1. Create a SUPR user account.
    2. Accept the user agreement.
    3. Request for membership in an existing NAISS project.
        - Here, you should specify project [LU 2023/7-42](https://supr.naiss.se/project/26321/), which is the MultiPark AI/ML project. I (Pär Halje) will be notified through the NAISS system, but you can also send me an email to let me know who you are and what you are up to.
    4. Apply for a LUNARC account.
        - In my experience, it can take a few days before they set up your account.
- When you have your LUNARC account, you need to set up a password and install an app on your phone for two-factor authentication. Here are guides for that:
    1. [Create a password](https://lunarc-documentation.readthedocs.io/en/latest/getting_started/login_password/)
    2. [Activating Pocket Pass authenticator](https://lunarc-documentation.readthedocs.io/en/latest/getting_started/authenticator_howto/)
- Now you are ready to log in. I recommend using the [virtual desktop](https://lunarc-documentation.readthedocs.io/en/latest/getting_started/using_hpc_desktop/), but you can also log in with just a [terminal](https://lunarc-documentation.readthedocs.io/en/latest/getting_started/login_howto/).


## Testing DeepLabCut

LUNARC uses a [module system](https://lunarc-documentation.readthedocs.io/en/latest/manual/manual_modules/) to dynamically load pre-installed software. To load the DeepLabCut module, you need to open a terminal and issue the following commands:
```
ml GCC/11.3.0
ml OpenMPI/4.1.4
ml DeepLabCut/2.3.6-CUDA-11.7.0
```
To try if DeepLabCut is properly installed you can start Python:
```
python
```
and then, within Python, import the DeepLabCut module:
```
import deeplabcut
```
It should now tell you that DLC 2.3.6 is loaded.

Note that DLC is installed without a graphical user interface. You therefore need to label your images on a different computer and then copy your project to COSMOS.


## Running DeepLabCut on an NVIDIA A100 GPU node

When running DLC directly in the terminal – like we did above – we run it on the "login" node, which does not give access to the GPU:s. To run it on the GPU:s, we need to submit the job through the resource manager [SLURM](https://lunarc-documentation.readthedocs.io/en/latest/manual/manual_intro/). This is done in 3 steps:

1. Write a Python script that does what you want.
2. Write a shell script that calls the Python script and also sets up the appropriate environment (like loading the DLC module).
3. Execute the shell script with the `sbatch` command.

Here is an example Python script that I have named `train.py`:
```
import deeplabcut as dlc
config_path="/home/phalje/Documents/DLC/Test-PH-2023-09-05/config.yaml"
dlc.train_network(config_path, shuffle=1, saveiters=10000, maxiters=100000)
```
Below is the accompanying shell script. I have named it `train.sh`:
```
#!/bin/bash

#SBATCH -t 00:50:00
#SBATCH -o result_%j.out
#SBATCH -e result_%j.err
#SBATCH -p gpua100

ml GCC/11.3.0
ml OpenMPI/4.1.4
ml DeepLabCut/2.3.6-CUDA-11.7.0

python train.py
```
The lines starting with `#SBATCH` tells SLURM how to submit the job; see the [LUNARC documentation](https://lunarc-documentation.readthedocs.io/en/latest/manual/submitting_jobs/manual_specifying_requirements/#accessing-gpus-in-the-lu-partition) for explanations.

To submit the job to SLURM, type
```
sbatch train.sh
```
The information that normally would be output to the terminal will instead be written to the files `result_%j.out` and `result_%j.err`, where `%j` is the ID number of the job.