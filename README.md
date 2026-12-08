# MS-LSTM-PQC-EEG
Quantum-classical multiscale LSTM framework for subject-level EEG-based depression detection.
MS-LSTM-PQC-EEG
A quantum-classical multiscale LSTM framework for subject-level EEG-based depression detection using the Mumtaz resting-state EEG dataset. The model combines multiscale temporal learning, parameterized quantum circuits (PQCs), and eyes-closed (EC) / eyes-open (EO) recording-condition information.
Repository contents
Notebook	Description
01_Preprocessing.ipynb	EEG filtering, normalization and segmentation
02_MS_LSTM.ipynb	Condition-aware MS-LSTM baseline
03_MS_LSTM_PQC_with_results.ipynb	Proposed hybrid model with original saved experimental outputs
04_Classical_Ablation.ipynb	Classical nonlinear replacement of the PQC branches
05_Additional_Analysis.ipynb	Paired statistical analysis, computational complexity and Integrated Gradients

Dataset
The experiments use the Mumtaz EEG dataset. Obtain the original EDF recordings from the dataset provider. Raw EEG data and trained model checkpoints are not distributed with this repository.

The main experiment uses merged EC and EO recordings from 63 subjects, 19 EEG channels, a sampling frequency of 256 Hz, nonoverlapping 2-second windows and five-fold subject-wise GroupKFold validation. Recording-level channel normalization is applied before segmentation.
Installation
For the quantum model and quantum-based analyses, use a separate Python 3.12 environment with the legacy Keras API:
python -m pip install -r requirements.txt
Set TF_USE_LEGACY_KERAS=1 before importing TensorFlow, as in the quantum notebooks. The original quantum run used TensorFlow 2.18.1 and TensorFlow Quantum 0.7.6. For the classical baseline and classical replacement reruns, use a separate environment with TensorFlow 2.21.0 and scikit-learn 1.6.1, along with NumPy, pandas and Jupyter. Do not install both TensorFlow versions in the same environment. GPU acceleration is recommended. The dependency list is not a complete environment lockfile.
Execution
1. Set the dataset and output directories in 01_Preprocessing.ipynb and run preprocessing.
2. Configure the input and output paths in the model notebooks and run the desired model. The default paths are intended for Kaggle.
3. Retain the fold-wise checkpoints, subject-level predictions and fold assignments produced by training.
4. Configure the CSV and checkpoint paths in 05_Additional_Analysis.ipynb to run the relevant analyses. Paired comparisons require matching held-out subject partitions. The optional comparison of additional controlled reruns requires the corresponding prediction files; these are not bundled. The Integrated Gradients implementation is reconstructed from the reported methodology and requires the original fold checkpoints to reproduce attributions for the original trained models.
Experimental results
For the 2-second merged EC+EO configuration under five-fold GroupKFold validation, the original MS-LSTM-PQC run achieved 92.05% mean fold subject-level accuracy (58 of 63 subjects correctly classified; pooled accuracy 92.06%). The MS-LSTM baseline rerun achieved 90.51% mean fold accuracy. Original saved hybrid-model outputs are included in the proposed model notebook. Exact numerical reproduction can depend on the software environment, hardware and training randomness.
