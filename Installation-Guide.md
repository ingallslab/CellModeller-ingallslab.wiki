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
Navigate to the directory containing the cloned repository. Then, install TrackRefiner and its dependencies in editable mode using:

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