# Conformer–GCN for EEG-Based Visual Decoding

**Reproducibility resources for the accepted IEEE Access article**

*Conformer–GCN: A Hybrid Spatial–Temporal Framework for EEG-Based Visual Decoding Using Visually Evoked Potentials*

Authors: Mohammad Rifat Ahmmad Rashid, Md. Al Ehtesum Korim, Sagar Karmoker, Raihan Ul Islam, Ahmed Wasif Reza, and Shamim H Ripon (East West University, Bangladesh).

## Overview

The model combines a Conformer encoder with graph convolution over EEG channels. The graph is initialised from phase-locking value (PLV) connectivity estimated from training data and refined with a regularised learnable adjacency correction. The study evaluates four visual categories: apple, car, flower, and human face.

These two released notebooks cover the six-seed stability experiment and the experiments added during peer review. They do not constitute every baseline notebook, checkpoint, or experiment from the article.

## Repository contents

| Notebook | Accepted manuscript evidence |
| --- | --- |
| [01_conformer_gcn_multiseed.ipynb](01_conformer_gcn_multiseed.ipynb) | Table 5: six segment-level 80/20 runs with seeds 4, 5, 123, 200, 500, and 1024 |
| [02_conformer_gcn_revision_experiments.ipynb](02_conformer_gcn_revision_experiments.ipynb) | Table 7: participant-disjoint evaluation; Table 8: graph ablation; Figure 12: channel removal |
| [Original Kaggle revision run](https://www.kaggle.com/code/rifat963/conformer-gcn-ieee-acess-paper-revision?scriptVersionId=375887995) | Version 2, saved run (~3 h, GPU T4 x2). Access to the original Kaggle dataset mount may differ for other users. |

## Dataset

[EEG Dataset for natural image recognition through Visual Stimuli, Version 2](https://data.mendeley.com/datasets/g9shp2gxhy/2) — Shamama Anwar, Nandan Tiwari, Vandana Bhattacharjee. DOI: [10.17632/g9shp2gxhy.2](https://doi.org/10.17632/g9shp2gxhy.2). License: CC BY 4.0.

**Original dataset publication:** N. Tiwari, S. Anwar, and V. Bhattacharjee, “EEG dataset for natural image recognition through visual stimuli,” *Data in Brief*, vol. 60, article 111639, June 2025. DOI: [10.1016/j.dib.2025.111639](https://doi.org/10.1016/j.dib.2025.111639). Please cite both this data descriptor and the Version 2 repository when using the dataset.

32 participants, 14 EEG channels, four classes; 6,100 segments derived from the recordings. Download and extract the EDF folders from the original dataset. Raw EEG recordings, participant records, questionnaires, and model checkpoints are not redistributed here.

## Running the notebooks

1. Clone this repository and download version 2 of the dataset.
2. Extract the VEP-EDF folder, preserving its class/subfolder hierarchy.
3. Install the packages in [requirements.txt](requirements.txt), for example with **pip install -r requirements.txt**. Use a GPU-enabled PyTorch environment.
4. Notebook 01: adjust **edf_folder** in the configuration cell or set VEP_EDF_FOLDER to your extracted path. If using Colab with your Drive, mount it yourself.
5. Notebook 02: in Kaggle, attach your own data, set **EDF_FOLDER** or VEP_EDF_FOLDER, and enable a GPU. The original Kaggle mount is documented in the code. Results are written under /kaggle/working/results/.
6. Run cells in order. Training is computationally substantial; hardware/software and seed variation may affect scores.

## Recorded results

The following are from the saved execution logs used in the accepted paper, not a new run.

### Six-seed stability — Table 5

| Seed | Best segment-level test accuracy |
| ---: | ---: |
| 4 | 99.34% |
| 5 | 99.43% |
| 123 | 99.34% |
| 200 | 99.75% |
| 500 | 99.34% |
| 1024 | 99.02% |
| **Mean ± sample SD** | **99.37% ± 0.23%** |

### Graph ablation — Table 8

| Configuration | 5-fold CV accuracy | Test accuracy |
| --- | ---: | ---: |
| PLV-only | 98.56% ± 0.17% | 99.26% |
| Learnable correction only | 98.48% ± 0.21% | 99.10% |
| PLV + correction | 98.67% ± 0.18% | 98.69% |

The ablation experiments are separate runs from the representative result (99.10% test accuracy) in Table 4.

### Participant-disjoint 5-fold evaluation — Table 7 (last epoch)

| Model | Accuracy |
| --- | ---: |
| Conformer–GCN | 19.48% ± 3.34% |
| Conformer | 20.76% ± 2.01% |

### Channel removal — Figure 12

| Condition | Test accuracy |
| --- | ---: |
| All channels | 99.02% |
| Top 3 removed | 82.46% |
| Bottom 3 removed | 89.59% |
| 3 random channels (20 draws) | 84.71% ± 4.54% |

Removal masks the scaled inputs at test time without retraining for each condition.

## Interpretation and limitations

Segment-level splits permit overlapping segments from the same recording to occur across partitions. The model may recognise recording- or participant-specific characteristics. Retaining the best test epoch is optimistic. Participant-disjoint evaluation falls to chance level; we do not claim generalisation to unseen participants or clinical validity. The graph-configuration ablation shows no reliable mean accuracy improvement in this setting.

The release copy of the six-seed notebook excludes exploratory analysis cells with obsolete hard-coded seed values and placeholder baseline scores that were not used in the accepted paper. Its summary computes statistics from the actual seed loop. The revision notebook retains code and aggregate results; participant-level diagnostics and platform metadata were removed. No new training run was performed for repository packaging.

## Citation and license

If using these notebooks, cite the article by its full title and authors above; a DOI citation can be added once an IEEE Xplore publication record is available. The repository code uses the [MIT license](LICENSE). The source dataset is independently CC BY 4.0; cite its creators and comply with its terms.
