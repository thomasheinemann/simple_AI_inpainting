# simple_AI_inpainting
A simple AI inpainting program

### Summary
This project is about creating a simple AI Inpainting benchmark system.
The necessary functions for selecting objects, displaying the masked object, AI parameters, and the result are included.

### Motivation
The motivation of this project is to demonstrate in a simple way how to perform inpainting with an own image file.

### Data sources 
As an udacity project, the pressturctured notebook, the app-module as well as some examplary images have been provided by udacity.

### Acknowledgements
This project was prestructured and precoded by the company "udacity" in the framework of a generative AI online course.


### Install/run instructions:
1. Create a conda environment (prerequisite is the installaation of conda) as exemplarily shown for the windows command prompt:
```
      projectfolder:> conda env create -f environment.yml -n simple_ai_inpainting_venv
      projectfolder:> conda activate simple_ai_inpainting_venv
```
      For deactivation use: conda deactivate

2. In the programming IDE select <conda directory>\envs\simple_ai_inpainting_venv\Scripts\python.exe as Kernel for the corresponding ipynb-file.

3. Run the ipynb-file

### Files in the repository
```
.gitignore
app.py                               # package for an interactive app provided by udacity
car.png
dragon.png
monalisa.png
README.md
environment.yml                     # list of packages covering a working configuration for a conda environment
requirements.txt                     # additional list of packages covering a working configuration for a python environment
simple_AI_inpainting.ipynb       # main Jupyter Notebook
LICENSE.txt
CODEOWNERS
```
