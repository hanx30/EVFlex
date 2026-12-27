# EVFlex

**The energy and capacity values of electric vehicles diverge as stationary storage expands**

Zhixin Han, Lei Cai, Yi Tan, Bolin Yu and Debin Fang

| Affiliation | Authors |
|---|---|
| Research Center for Complexity Science and Management, Wuhan University, Wuhan, 430072, China | Zhixin Han · Yi Tan · Debin Fang |
| State Key Laboratory of Water Resources Engineering and Management, Wuhan University, Wuhan, 430072, China | Zhixin Han · Debin Fang |
| School of Management and Engineering, Nanjing University, Nanjing, China | Lei Cai |
| The Institute for Carbon Neutrality, Wuhan University, Wuhan, 430072, China | Bolin Yu |
| Research Center for Forging a Strong Sense of Community for the Chinese Nation, South-Central Minzu University, Wuhan, 430074, China | Debin Fang |

**Corresponding author** · Debin Fang (dbfang@whu.edu.cn)

[Download the public replication package](https://github.com/hanx30/EVFlex/releases/latest/download/EVFlex_Public_Replication.zip) · [Release notes](https://github.com/hanx30/EVFlex/releases)

Choose **EVFlex_Public_Replication.zip** under **Assets**. GitHub’s automatic source archives contain this landing page only. The release includes the Python and C++ models, scenarios, derived provincial inputs, reference outputs, two Source Data workbooks and verification tests.

## Reproduce the results

Extract the archive, open the EVFlex directory and follow its README for Linux or WSL2, Python 3.12 and the numerical dependencies. Use a fresh directory outside the project for each run.

```bash
python -B run_study.py --mode quick --out ../quick
python -B recompute.py --out ../annual
```

The quick workflow checks archived estimates, runs independent sample calculations and exports the figure and table data. The second command solves the annual dispatch and replays the paired calendar assessment for Table 1 using the supplied derived inputs. The package also contains scripts for the weather, siting and scheduling experiments.

## Data access

The release omits individual charging records, third-party market and meter series, project-level source records and the boundary layer and artwork for Fig. 5. It includes the provincial figure values and plotting code. See **DATA_ACCESS.md** and **provider/README.md** inside the package for source links, permissions and preparation steps. The full workflow requires separately obtained inputs. Keep all private inputs and generated private workspaces outside the repository.

SHA-256 of EVFlex_Public_Replication.zip

`8a3326b7616ba5358e90f08260978333eaedf2981585fc194d149ca5649d53cc`
