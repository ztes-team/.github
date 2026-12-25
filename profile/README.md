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
| [**OEE Evolutive Consensus**](https://github.com/ztes-team/oee-evolutive-consensus) | The executable supplement of *Evolutive consensus for agentic AI* (Facta Universitatis, 2026): every claim of the paper with its evidence, and registered studies of guardrails, interleavings, historical cases and three debates on agentic AI (prompt injection, reward hacking by the tests, shutdown resistance) as instances of the governance pattern of the calculus. | [10.5281/zenodo.25642899](https://doi.org/10.5281/zenodo.25642899) |
| [**OEE Blockchain**](https://github.com/ztes-team/oee-blockchain) | Minimal evidence of event order for deterministic agents under evolving rules, with machine-to-machine payments on blockchains as the worked domain: how many confirmations of order a verifier with the complete local streams needs for the outcome of a decision and for the history it rests on, checked on ZTES Minimal and on Hyperledger Fabric. | — |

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

## Publications

### Journal articles

- Ivanović, A.; Radenković, M.; Prokhorov, S.; Labus, A.; Radenković, B.
  Zero Tier Execution Substrate for Evolutionary Software Systems. *Systems* 2026, 14, 547.
  [10.3390/systems14050547](https://doi.org/10.3390/systems14050547)
- Radenković, M.; Radosavljević, N.; Labus, A.; Prokhorov, S.; Radenković, B.
  Evolutive consensus for agentic AI: OEE incompleteness of external guardrails and the execution
  calculus for safe evolutive agents. *Facta Universitatis, Series: Electronics and Energetics*
  2026, 39(4), 723–765. [10.2298/FUEE2604723R](https://doi.org/10.2298/FUEE2604723R),
  [page in the journal](https://casopisi.junis.ni.ac.rs/index.php/FUElectEnerg/article/view/14966)

### Conference papers

- Radenković, M.; Labus, A.; Prokhorov, S.; Radenković, B.
  The Being of Evolutive AI: Discrete Execution and Continuous Perception in OEE Space.
  *7th International Workshop Engineering Technologies and Computer Science (EnT 2026)*, IEEE, 2026.
  [10.1109/EnT71019.2026.11736265](https://doi.org/10.1109/EnT71019.2026.11736265)
- Ivanović, A.; Škarić, M.
  Explaining the Decision, Not the Model: Causal-History Explanation as a Property of the Execution
  Substrate. *7th International Workshop Engineering Technologies and Computer Science (EnT 2026)*,
  IEEE, 2026.

### Preprints

The versions to which the repositories refer.

- Škarić, M.; Ivanović, A.; Radenković, M.; Prokhorov, S.; Labus, A.; Radenković, B.
  *A Calculus of Execution for Interacting Binary Relations*. Preprint, version 8, Zenodo, 2026.
  [All versions: 10.5281/zenodo.20474341](https://doi.org/10.5281/zenodo.20474341)
- Radenković, M.; Prokhorov, S.; Labus, A.; Radenković, B.
  *Observable, Governable, Cooperative: A Taxonomy of Heuristic Knowledge in the OEE Calculus*.
  Preprint, version of 16 December 2026, Zenodo, 2026.
  [10.5281/zenodo.25294589](https://doi.org/10.5281/zenodo.25294589)

## Citing

Each repository has a `CITATION.cff` file; GitHub's **Cite this repository** button gives the
reference in APA and BibTeX. Please cite the paper together with the software version you used.

## Team

The software and its documentation are the work of the ZTES team. Parts of them were prepared with
the help of AI assistants (Claude, ChatGPT); the team reviewed every proposal before accepting it.
The team brings together the co-authors of our papers (in the alphabetical order of surnames):

- Aleksandar Ivanović, Enon Solutions, Belgrade
- Aleksandra Labus, University of Belgrade, Faculty of Organizational Sciences, [ORCID 0000-0002-7716-5845](https://orcid.org/0000-0002-7716-5845)
- Marta Magovčević, University of Belgrade, Faculty of Organizational Sciences
- Lazar Marković, University of Belgrade, Faculty of Organizational Sciences
- Sergei Prokhorov, S.I. Vavilov Institute for the History of Science and Technology, Russian Academy of Sciences, Moscow, [ORCID 0000-0002-1874-8602](https://orcid.org/0000-0002-1874-8602)
- Božidar Radenković, University of Belgrade, Faculty of Organizational Sciences, [ORCID 0000-0003-2111-7788](https://orcid.org/0000-0003-2111-7788)
- Miloš Radenković, School of Computing, Union University, Belgrade, [ORCID 0000-0002-1708-9799](https://orcid.org/0000-0002-1708-9799)
- Milan Škarić, Enon Solutions, Belgrade

Code is released under the MIT license; records, results and documentation under CC BY 4.0.
