## Create a Conda Environment (optional but recommended)

To avoid conflicts with other tools, it’s best to install CellModeller in an isolated environment. You can do this with Conda:

Here's how you can set it up:

Create a new environment named `cellmodeller` by running the following command in your terminal:
```
conda create -n cellmodeller python=3.10
conda activate cellmodeller
```

## Clone the CellModeller Repository
Use the Git command to clone the CellModeller repository to your local machine:

```
git clone https://github.com/ingallslab/CellModeller-ingallslab.git
```

## Install CellModeller
Navigate to the directory containing the cloned repository. Then, install CellModeller and its dependencies in editable mode using:

```
cd CellModeller-ingallslab
pip install -e .
```

## Dependencies
CellModeller relies on the following libraries:
- numpy
- scipy
- pyopengl
- mako
- pyqt5
- pyopencl
- reportlab
- matplotlib
- vtk
- pyabc
- opencv-python
- scikit-image
- alphashape

## Running CellModeller
To make sure there is no problem and you can use CellModeller, run the following command as an example of running a CellModeller simulation in the terminal:

`
python Scripts/batch.py Examples/Tutorial_1/Tutorial_1a.py
`

Also, your operating system has a graphical desktop environment, you can run the following command to open the CellModeller GUI:

`
python Scripts/CellModellerGUI.py
`

Then, in the GUI, you can open a simulation such as:

`
Examples/Tutorial_1/Tutorial_1a.py
`

## Common Issue
By running the above command to start a CellModeller simulation, you might encounter an error like:

```
platforms = cl.get_platforms()

pyopencl._cl.LogicError: clGetPlatformIDs failed: PLATFORM_NOT_FOUND_KHR
```

This means that PyOpenCL cannot find any available OpenCL platforms on your system.

To solve this problem, depending on whether a GPU is available or not, there are the following possible solutions:
### No GPU available (CPU-only setup)
You can use the portable CPU OpenCL runtime POCL via Conda.

```
# Install OpenCL CPU runtime (POCL), ICD loader, and test tool

conda install -c conda-forge pocl ocl-icd clinfo

# Install OpenGL libraries for the GUI

conda install -c conda-forge pyopengl-accelerate libglu libglvnd

# Optional: headless OpenGL rendering (no display)

conda install -c conda-forge osmesa mesalib
```

Then set:

```
export OCL_ICD_VENDORS="$CONDA_PREFIX/etc/OpenCL/vendors/"

export PYOPENGL_PLATFORM=osmesa    # only for headless systems

export PYOPENCL_COMPILER_OUTPUT=1  # show OpenCL kernel compile logs
```
### GPU available
If you are on a cluster using a job scheduler like Slurm, you usually need to load the right GPU module before running CellModeller.

If you are not running on a job scheduler, ensure that the latest GPU driver for your specific hardware is installed and properly configured on your system.