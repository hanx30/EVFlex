# EVFlex

**The energy and capacity values of electric vehicles diverge as stationary storage expands**

Zhixin Han, Yi Tan and Debin Fang

[Download the public replication package](https://github.com/hanx30/EVFlex/releases/latest/download/EVFlex_Public.zip) · [Release notes](https://github.com/hanx30/EVFlex/releases)

Choose **EVFlex_Public.zip** under **Assets**. GitHub’s automatic source archives contain this landing page only. The release includes the Python and C++ models, scenarios, derived provincial inputs, reference outputs, two Source Data workbooks and verification tests.

## Reproduce the results

Extract the archive, open the EVFlex directory and follow its README for Linux or WSL2, Python 3.12 and the numerical dependencies. Use a fresh directory outside the project for each run.

```bash
python -B run_study.py --mode quick --out ../quick
python -B recompute.py --out ../annual
```

The quick workflow checks archived results and independent examples. The second command solves the annual dispatch and replays the capacity assessment for Table 1. The package also contains scripts for the weather, siting and scheduling experiments.

## Data access

The release omits individual charging records, third-party market and meter series, project-level source records and the boundary layer and artwork for Fig. 5. It includes the provincial figure values and plotting code. See **DATA_ACCESS.md** and **provider/README.md** inside the package for source links, permissions and preparation steps. The full workflow requires separately obtained inputs. Keep all private inputs and generated private workspaces outside the repository.

SHA-256 of EVFlex_Public.zip

`7f91577227be9497da5f0ea513456aa4570799f590e44551a75b89dc97232a28`
