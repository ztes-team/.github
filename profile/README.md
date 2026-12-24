# ZTES Team

Open software and evidence for the **OEE calculus**, a model of execution for evolutive systems and
adaptive agents. In every run, an ontology proposes each step, a criterion admits it, and the step
is appended to a single record. Any result can therefore be replayed and checked.

## Repositories

| Repository | What it holds | Archive |
|---|---|---|
| [**ZTES Minimal**](https://github.com/ztes-team/ztes-minimal) | The Zero Tier Execution Substrate. It executes OEE systems, records every admitted event and replays the record to verify it. Supports governed rule changes at run time and concurrent and distributed execution (Redis). | [10.5281/zenodo.24416119](https://doi.org/10.5281/zenodo.24416119) |
| [**OEE Heuristic Agents**](https://github.com/ztes-team/oee-heuristic-agents) | Adaptive and cooperative heuristic search on ZTES: VNS on the travelling salesman problem, time windows, SAT with clause learning and symmetry. Prespecified experiments with deterministic replay and counterfactual tests of individual decisions. | [10.5281/zenodo.24416246](https://doi.org/10.5281/zenodo.24416246) |
| [**OEE History and Creation**](https://github.com/ztes-team/oee-history-creation) | Seobe, the executable instance of *An Ontology of History and Creation for Evolutionary AI Systems*: learners that agree on every test while the record shows which was installed, a criterion transformed under evolutive consensus, and the patterns of migration, the circle dance and Aspasia's quadrangle with their registered studies. Formerly `seobe`. | — |
| [**OEE Blockchain**](https://github.com/ztes-team/oee-blockchain) | Admission and evidence of event order for machine-to-machine payments on blockchains with evolving rules: how many confirmations of order a verifier with the complete local streams needs for the outcome of an admission and for the history it rests on. | — |

`ztes-minimal` is the substrate; every application of the calculus is named `oee-<domain>`.

## Try it

Python 3.12 or later.

```bash
git clone https://github.com/ztes-team/ztes-minimal.git
cd ztes-minimal
pip install -r requirements.txt
python -m ztes run examples/sqrt2        # execute, show the record, replay it
```

```bash
git clone https://github.com/ztes-team/oee-heuristic-agents.git
cd oee-heuristic-agents
pip install -r requirements.txt
python -m ztes run examples/vns                                 # cooperative VNS on fri26
python -B examples/tsp-replay/show_decision.py RR-1-2000 1851   # one decision, four counterfactual worlds
```

## Papers

- Škarić, M.; Ivanović, A.; Radenković, M.; Prokhorov, S.; Labus, A.; Radenković, B.
  *A Calculus of Execution for Interacting Binary Relations*. Preprint, Zenodo, 2026.
  [10.5281/zenodo.20474341](https://doi.org/10.5281/zenodo.20474341)
- Radenković, M.; Prokhorov, S.; Labus, A.; Radenković, B.
  *Observable, Governable, Cooperative: A Taxonomy of Heuristic Knowledge in the OEE Calculus*.
  Preprint, Zenodo, 2026. [10.5281/zenodo.25294588](https://doi.org/10.5281/zenodo.25294588)
- Ivanović, A.; Radenković, M.; Prokhorov, S.; Labus, A.; Radenković, B.
  Zero Tier Execution Substrate for Evolutionary Software Systems. *Systems* 2026, 14, 547.
  [10.3390/systems14050547](https://doi.org/10.3390/systems14050547)
- Radenković, M.; Radosavljević, N.; Labus, A.; Prokhorov, S.; Radenković, B.
  Evolutive consensus for agentic AI: OEE incompleteness of external guardrails and the execution
  calculus for safe evolutive agents. *Facta Universitatis, Series: Electronics and Energetics*
  2026, 39(4), 723–765. [Article page](https://casopisi.junis.ni.ac.rs/index.php/FUElectEnerg/article/view/14966)
- Radenković, M.; Labus, A.; Prokhorov, S.; Radenković, B.
  The Being of Evolutive AI: Discrete Execution and Continuous Perception in OEE Space. *EnT 2026*,
  IEEE, 2026. [10.1109/EnT71019.2026.11736265](https://doi.org/10.1109/EnT71019.2026.11736265)

## Citing

Each repository has a `CITATION.cff` file; GitHub's **Cite this repository** button gives the
reference in APA and BibTeX. Please cite the paper together with the software version you used.

## Team

The software and its documentation are the work of the ZTES team. Parts of them were prepared with
the help of AI assistants (Claude, ChatGPT); the team reviewed every proposal before accepting it.
The team brings together the co-authors of our papers:

- Milan Škarić, Enon Solutions, Belgrade
- Aleksandar Ivanović, Enon Solutions, Belgrade
- Miloš Radenković, School of Computing, Union University, Belgrade, [ORCID 0000-0002-1708-9799](https://orcid.org/0000-0002-1708-9799)
- Sergei Prokhorov, S.I. Vavilov Institute for the History of Science and Technology, Russian Academy of Sciences, Moscow, [ORCID 0000-0002-1874-8602](https://orcid.org/0000-0002-1874-8602)
- Aleksandra Labus, University of Belgrade, Faculty of Organizational Sciences, [ORCID 0000-0002-7716-5845](https://orcid.org/0000-0002-7716-5845)
- Božidar Radenković, University of Belgrade, Faculty of Organizational Sciences, [ORCID 0000-0003-2111-7788](https://orcid.org/0000-0003-2111-7788)
- Lazar Marković, University of Belgrade, Faculty of Organizational Sciences
- Marta Magovčević, University of Belgrade, Faculty of Organizational Sciences

Code is released under the MIT license; records, results and documentation under CC BY 4.0.
