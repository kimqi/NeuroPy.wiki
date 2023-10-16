# Installing NeuroPy
## Minimum Requirements
- Python 3.9 or higher
- NumPy 1.20.2 or higher
- SciPy 1.6.2. or higher

## Step-by-step Installation
#### 1. Install Mamba
- Mamba is a fast, flexible, and multi-platform package manager. It helps manage Python environments and dependencies.
- Visit [Mamba Installation Guide](https://mamba.readthedocs.io/en/latest/mamba-installation.html) for detailed installation instructions.

#### 2. Fork the Repository
- We recommend forking the repository rather than cloning, because this allows you to freely experiment with changes without affecting the source,
- Navigate to [NeuroPy's GitHub page](https://github.com/diba-lab/NeuroPy) and click on the "Fork" button at the top right.

#### 3. Clone Your Forked Repository
- On your forked GitHub repository page, click the "Code" button and copy the URL.
- In your local machine's terminal or command prompt, navigate to the directory where you want to place the code.
- Run:
```
git clone [insert github link here]
```

#### 4. Navigate to the "NeuroPy" Directory
- You can use the terminal or command prompt to change into the cloned directory:
```
cd NeuroPy
```

#### 5. Setting Up the Environment
It's essential to set up a proper Python environment for your projects. This ensures that all the required dependencies and packages are correctly installed.
Depending on your preference, choose either the stable version or the latest beta version:
- For a stable environment, run:
```
mamba env create -f environment.yml
```
- For the most up-to-date beta version, run:
```
mamba env create -f environment_beta.yml
```

#### 6. Setting Up Python Path:
-  This is to setup your Python environment so that it knows where to find the NeuroPy code.
- Add the NeuroPy directory to your Python path. The exact method can vary based on your preferred Python interactive environment (e.g., Jupyter, IPython). Generally, this involves appending the path of your NeuroPy directory to the PYTHONPATH environment variable.