<h1 align="center">Concatenate raws</h1>

<p align="center">
  Concatenate multiple MNE raw files end to end into a single raw file.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.756"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.756-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Concatenate multiple MNE raw files end to end into a single raw file.**

Joins several MNE raw files end to end with `mne.concatenate_raws()`, for example multiple runs or sessions of the same recording, and writes one `raw.fif` together with an HTML QC report and a `product.json` summary. Before concatenating, the channel order and the order of the bad channels are normalised across the inputs. All inputs must share the same set of channels and the same set of bad channels, otherwise the app stops with an error.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/mne/raw` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 32 GB memory · 0.42 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.756](https://doi.org/10.25663/brainlife.app.756) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `raw` | `neuro/meeg/mne/raw` | yes | Continuous MNE raw files to concatenate (one or more). All files must share the same set of channels and the same bad channels. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` (tag `concatenated`) | Concatenated raw data (`raw.fif`). |
| `out_report` | `report/html` | HTML QC report of the concatenation (`report.html`). |

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.756](https://doi.org/10.25663/brainlife.app.756), choose one or more `neuro/meeg/mne/raw` datasets from your project as the `raw` input and press **Execute**. The concatenated data are saved to your project as `neuro/meeg/mne/raw` (tag `concatenated`) and the QC report as `report/html`.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/); the App runs in `brainlifemeeg/mne:1.12.1`.

1. Clone the repository with its submodules:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/concat.git
   cd concat
   ```

2. Create `config.json` with the list of input files:

   ```json
   {
       "raw": [
           "/path/to/sub-01_task-example_run-01_raw.fif",
           "/path/to/sub-01_task-example_run-02_raw.fif"
       ]
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

   The results are written to `out_dir/` and `out_report/`, and `product.json` to the working directory.

## Configuration Parameters

| Key | Type | Default | Description |
|---|---|---|---|
| `raw` | list | `required` | Paths to the input raw `.fif` files to concatenate, in the order they are joined. Supplied by brainlife.io from the `raw` input. |

## Technical Details

- **Execution**: Python with MNE-Python and the shared `brainlife_utils` library
- **Data format**: MNE `.fif` format (compatible with all downstream brainlife.io Apps)
- **Concatenation**: uses `mne.concatenate_raws()` after normalising channel order and bad-channel order across inputs
- **Preloading**: all files are preloaded into memory before concatenation
- **Report generation**: automatic HTML report with a per-file summary table, the concatenated raw data and the channel list
- **Output size**: MNE writes `.fif` data larger than 2 GB as several files (`raw.fif`, `raw-1.fif`, ...); reading `raw.fif` with `mne.io.read_raw_fif` loads the parts automatically

## Limitations

- All inputs must have the same set of channels and the same set of bad channels. Only the order may differ (it is normalised automatically); a different set raises an error.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Concatenate raws. brainlife.io App. [doi:10.25663/brainlife.app.756](https://doi.org/10.25663/brainlife.app.756)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Kamilya Salibayeva (https://github.com/KSalibay)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
