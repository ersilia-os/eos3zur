# Estate Molecular Descriptors

Calculates 79 electrotopological-state indices, descriptors introduced by Kier and Hall that fuse each atoms electronic character with its position in the molecular graph. Every atom type receives a value combining its intrinsic state with perturbation from all other atoms, weighted by topological distance, so the resulting profile registers both what an atom is and where it sits. Computed here through the molfeat implementation from Datamol, deterministically from the two-dimensional structure and with no conformer required.

This model was incorporated on 2023-04-11.
Last packaged on 2026-08-31.

## Information
### Identifiers
- **Ersilia Identifier:** `eos3zur`
- **Slug:** `molfeat-estate`

### Domain
- **Task:** `Representation`
- **Subtask:** `Featurization`
- **Biomedical Area:** `Any`
- **Target Organism:** `Any`
- **Tags:** `Fingerprint`, `Descriptor`

### Input
- **Input:** `Compound`
- **Input Dimension:** `1`

### Output
- **Output Dimension:** `79`
- **Output Consistency:** `Fixed`
- **Interpretation:** 79 electrotopological-state indices describing electronic and topological character per atom type.

Below are the **Output Columns** of the model:
| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| feat_00 | float | high | Feature 0 for the Estate descriptors |
| feat_01 | float | high | Feature 1 for the Estate descriptors |
| feat_02 | float | high | Feature 2 for the Estate descriptors |
| feat_03 | float | high | Feature 3 for the Estate descriptors |
| feat_04 | float | high | Feature 4 for the Estate descriptors |
| feat_05 | float | high | Feature 5 for the Estate descriptors |
| feat_06 | float | high | Feature 6 for the Estate descriptors |
| feat_07 | float | high | Feature 7 for the Estate descriptors |
| feat_08 | float | high | Feature 8 for the Estate descriptors |
| feat_09 | float | high | Feature 9 for the Estate descriptors |

_10 of 79 columns are shown_
### Source and Deployment
- **Source:** `Local`
- **Source Type:** `External`
- **DockerHub**: [https://hub.docker.com/r/ersiliaos/eos3zur](https://hub.docker.com/r/ersiliaos/eos3zur)
- **Docker Architecture:** `AMD64`, `ARM64`
- **S3 Storage**: [https://ersilia-models-zipped.s3.eu-central-1.amazonaws.com/eos3zur.zip](https://ersilia-models-zipped.s3.eu-central-1.amazonaws.com/eos3zur.zip)
- **Apptainer**: [https://models-sif.s3.eu-north-1.amazonaws.com/eos3zur_v2.sif](https://models-sif.s3.eu-north-1.amazonaws.com/eos3zur_v2.sif)

### Resource Consumption
- **Model Size (Mb):** `1`
- **Environment Size (Mb):** `5976`
- **Image Size (Mb):** `5948.91`

**Computational Performance (seconds):**
- 10 inputs: `27.21`
- 100 inputs: `17`
- 10000 inputs: `161.3`

### References
- **Source Code**: [https://molfeat.datamol.io/featurizers/estate](https://molfeat.datamol.io/featurizers/estate)
- **Publication**: [https://doi.org/10.1023/A:1015952613760](https://doi.org/10.1023/A:1015952613760)
- **Publication Type:** `Peer reviewed`
- **Publication Year:** `1990`
- **Ersilia Contributor:** [GemmaTuron](https://github.com/GemmaTuron)

### License
This package is licensed under a [GPL-3.0](https://github.com/ersilia-os/ersilia/blob/master/LICENSE) license. The model contained within this package is licensed under a [Apache-2.0](LICENSE) license.

**Notice**: Ersilia grants access to models _as is_, directly from the original authors, please refer to the original code repository and/or publication if you use the model in your research.


## Use
To use this model locally, you need to have the [Ersilia CLI](https://github.com/ersilia-os/ersilia) installed.
The model can be **fetched** using the following command:
```bash
# fetch model from the Ersilia Model Hub
ersilia fetch eos3zur
```
Then, you can **serve**, **run** and **close** the model as follows:
```bash
# serve the model
ersilia serve eos3zur
# generate an example file
ersilia example -n 3 -f my_input.csv
# run the model
ersilia run -i my_input.csv -o my_output.csv
# close the model
ersilia close
```

## About Ersilia
The [Ersilia Open Source Initiative](https://ersilia.io) is a tech non-profit organization fueling sustainable research in the Global South.
Please [cite](https://github.com/ersilia-os/ersilia/blob/master/CITATION.cff) the Ersilia Model Hub if you've found this model to be useful. Always [let us know](https://github.com/ersilia-os/ersilia/issues) if you experience any issues while trying to run it.
If you want to contribute to our mission, consider [donating](https://www.ersilia.io/donate) to Ersilia!
