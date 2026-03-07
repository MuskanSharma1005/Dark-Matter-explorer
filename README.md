Weak Lensing Mass Mapping for Dark Matter Detection

Overview
This project implements a deep learning pipeline for weak gravitational lensing analysis to estimate the distribution of dark matter in the universe. Weak lensing slightly distorts the shapes of distant galaxies due to gravitational fields created by massive structures such as dark matter halos.
The model learns to predict galaxy ellipticity parameters (e1, e2) from galaxy images while accounting for Point Spread Function (PSF) distortions using star images. The predicted shear values are then aggregated to reconstruct a dark matter convergence (κ) mass map.

Project Pipeline
The workflow consists of the following major steps:
Dataset Preparation
Image Preprocessing
Deep Learning Model Training
Shear Prediction
Mass Map Reconstruction

Dataset
The model expects the following inputs:
1. Galaxy Images
Images of galaxies affected by gravitational lensing.
Supported formats:
.fits
.png
.jpg
.jpeg
2. Star Images
Star images represent the Point Spread Function, which models distortions introduced by telescopes and atmosphere.
3. Labels
If a labels.csv file is not provided, the script generates dummy ellipticity labels for demonstration purposes.
Each galaxy has two ellipticity parameters:
e1 → horizontal distortion
e2 → vertical distortion

Dependencies
Install required libraries:
pip install astropy==5.2.2 torch torchvision numpy pandas matplotlib tqdm pillow
Additional libraries used:
PyTorch
Astropy
NumPy
Matplotlib
SciPy
PIL

Data Loading
The dataset loader:
Reads galaxy and star images
Normalizes pixel values
Resizes images to 64 × 64
Applies data augmentation
Augmentations include:
Horizontal flip
Vertical flip
Rotation (0°, 90°, 180°, 270°)
Ellipticity values are adjusted accordingly during transformations.

Model Architecture
The project uses a Convolutional Neural Network (CNN) called ShapeNet.
Input
2 channels:
Galaxy image
PSF (star) image
Architecture:
Input (2 × 64 × 64)
↓
Conv2D (32 filters)
↓
Conv2D (64 filters, stride=2)
↓
Conv2D (128 filters)
↓
Conv2D (256 filters, stride=2)
↓
Adaptive Average Pooling
↓
Fully Connected Layers
↓
Output (e1, e2)
Output
[e1, e2]
These represent the galaxy shear components.

Training Configuration
Parameter	Value
Batch Size	64
Epochs	20
Learning Rate	0.001
Image Size	64
Loss Function	Mean Squared Error
Optimizer	Adam
Learning rate scheduling is applied using: ReduceLROnPlateau

Evaluation Metrics
The model is evaluated using: RMSE
Root Mean Square Error between predicted and true ellipticity.
Bias Metrics
Two bias parameters are computed:
m → multiplicative bias
c → additive bias
These are standard metrics used in weak lensing studies.

Dark Matter Mass Map Reconstruction
After training, predicted shear values are used to reconstruct a mass distribution map.
Steps:
Generate galaxy positions in a sky grid.
Aggregate predicted shear values.
Create 2D shear maps:
e1 map
e2 map
Apply Gaussian smoothing.
Estimate the convergence map.
Convergence Map
κ ≈ √(e1² + e2²)
This acts as an approximate proxy for dark matter density.

Output Visualizations
The code generates three maps:
Shear e1 Map
Shear e2 Map
Dark Matter Convergence (κ) Map
These visualizations represent the estimated dark matter distribution.

Model Checkpoints
The best-performing model is automatically saved during training.

Example Prediction Visualization
The script also displays validation samples showing:
Galaxy image
Predicted ellipticity
Ground truth ellipticity
Example output:
pred = (0.021, -0.014)
true = (0.018, -0.010)

Project Applications
This pipeline demonstrates how deep learning can assist astrophysical research, particularly in:
Dark matter detection
Cosmology studies
Weak gravitational lensing analysis
Large-scale sky survey data processing

Future Improvements
Potential improvements include:
Using real cosmology datasets (e.g., Euclid, LSST, DES)

Transformer-based models

Improved PSF modeling

Physical lensing inversion methods (Kaiser-Squires reconstruction)

Uncertainty estimation
