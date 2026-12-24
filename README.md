<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-cells-dark.svg" />
  <img src="./assets/banner-cells-light.svg" width="100%" alt="Gökhan Özsari, Project Lead of SciLifeLab OMERO, Research Engineer at Chalmers e-Commons and Data Engineer at SciLifeLab Data Centre" />
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/gozsari"><img src="https://img.shields.io/badge/LinkedIn-0F766E?style=flat" alt="LinkedIn" /></a>
  <a href="https://scholar.google.com/citations?user=4WdOLK8AAAAJ&hl=en"><img src="https://img.shields.io/badge/Google_Scholar-0F766E?style=flat&logo=googlescholar&logoColor=white" alt="Google Scholar" /></a>
  <a href="mailto:gokhan.ozsari@chalmers.se"><img src="https://img.shields.io/badge/Work_email-0F766E?style=flat" alt="Work email: gokhan.ozsari@chalmers.se" /></a>
  <a href="mailto:gozsari@gmail.com"><img src="https://img.shields.io/badge/Personal_email-0F766E?style=flat&logo=gmail&logoColor=white" alt="Personal email: gozsari@gmail.com" /></a>
</p>

I lead SciLifeLab OMERO, a bioimage data management service for life science researchers in Sweden. I'm also a Research Engineer at Chalmers e-Commons and a Data Engineer at SciLifeLab Data Centre, with a Ph.D. in Computer Engineering and over 10 years of experience across academia and research infrastructure. Alongside OMERO, I build machine learning tools for protein and drug discovery research, and teach data science.

**Focus:** Bioimage Data Management · Research Infrastructure · Graph Neural Networks · Explainability · MLOps · Open Science and FAIR data

## Leading SciLifeLab OMERO

<a href="https://omero.scilifelab.se/landing/"><img src="./assets/projects/omero.svg" width="100%" alt="Illustration of microscopy images flowing into a shared store and out to people and compute" /></a>

**Project Lead since August 2026 · Developer 2024 to August 2026**

SciLifeLab OMERO gives life science researchers in Sweden and SciLifeLab facilities a shared place to store, view, annotate and share microscopy data. It is built on the open-source OMERO platform and is currently in its prototype phase.

Working with the OMERO team, my contributions include:

- **Platform:** running OMERO on Kubernetes with GitOps, including sign-in, backups and database upgrades
- **Access and quotas:** syncing projects, users and storage allocations from SUPR, the Swedish system for research resource applications
- **Performance:** benchmarking GPU training on image data read from OMERO, S3 and local storage
- **User experience:** the public website and user documentation

[Service](https://omero.scilifelab.se/landing/) · [Documentation](https://omero.scilifelab.se/docs/) · [Website source](https://github.com/ScilifelabDataCentre/omero-landing-page)

## Research Tools

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/gozsari/PocketDock"><img src="./assets/projects/pocketdock.svg" width="100%" alt="Illustration of a ligand docking into a protein pocket" /></a>
      <h3>PocketDock</h3>
      <p>Predict binding pockets, dock single ligands or whole libraries, and profile ADMET properties in the browser.</p>
      <p><a href="https://github.com/gozsari/PocketDock">GitHub</a> · <a href="https://pocketdock.readthedocs.io">Docs</a> · <a href="https://doi.org/10.5281/zenodo.20316456">DOI</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/gozsari/DTA-GNN"><img src="./assets/projects/dta-gnn.svg" width="100%" alt="Illustration of a molecular graph passing through a neural network to an affinity plot" /></a>
      <h3>DTA-GNN</h3>
      <p>Build leakage-free drug-target affinity datasets from ChEMBL and train graph neural networks for any target.</p>
      <p><a href="https://github.com/gozsari/DTA-GNN">GitHub</a> · <a href="https://www.sciencedirect.com/science/article/pii/S2352711026001639">Paper</a> · <a href="https://dta-gnn.readthedocs.io">Docs</a> · <a href="https://dta-gnn.serve.scilifelab.se/">Demo</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://git.chalmers.se/ozsari/capim-app"><img src="./assets/projects/capim.svg" width="100%" alt="Illustration of a multimeric protein with its catalytic site highlighted" /></a>
      <h3>CAPIM</h3>
      <p>Predict and analyse catalytic activity and catalytic sites in multimer proteins.</p>
      <p><a href="https://git.chalmers.se/ozsari/capim-app">GitLab</a> · <a href="https://onlinelibrary.wiley.com/doi/10.1002/pro.70347">Paper</a> · <a href="https://capim-app.serve.scilifelab.se">Website</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/gozsari/SLPred"><img src="./assets/projects/slpred.svg" width="100%" alt="Illustration of a cell with a location pin on the nucleus" /></a>
      <h3>SLPred</h3>
      <p>Predict the subcellular localization of human proteins using multi-view learning.</p>
      <p><a href="https://github.com/gozsari/SLPred">GitHub</a> · <a href="https://academic.oup.com/bioinformatics/article/38/17/4226/6633921">Paper</a> · <a href="https://slpred.kansil.org/">Website</a></p>
    </td>
  </tr>
</table>

**More open source**

- [Awesome GNN-based Drug Discovery](https://github.com/gozsari/Awesome-GNN-based-drug-discovery): curated papers, resources and tools <img src="https://img.shields.io/github/stars/gozsari/Awesome-GNN-based-drug-discovery?style=flat-square&label=stars&color=0F766E" alt="GitHub stars" align="center" />
- [ProtFeat](https://github.com/gozsari/ProtFeat): protein feature extraction built on POSSUM and iFeature <img src="https://img.shields.io/github/stars/gozsari/ProtFeat?style=flat-square&label=stars&color=0F766E" alt="GitHub stars" align="center" />

## Publications

- **DTA-GNN: a toolkit for constructing target-specific drug–target affinity datasets and training graph neural networks**<br />
  *SoftwareX*, 2026 · [doi:10.1016/j.softx.2026.102671](https://doi.org/10.1016/j.softx.2026.102671)
- **CAPIM: Catalytic activity and site prediction and analysis tool in multimer proteins**<br />
  *Protein Science*, 2025 · [doi:10.1002/pro.70347](https://doi.org/10.1002/pro.70347)
- **SLPred: a multi-view subcellular localization prediction tool for multi-location human proteins**<br />
  *Bioinformatics*, 2022 · [doi:10.1093/bioinformatics/btac458](https://doi.org/10.1093/bioinformatics/btac458)

See [Google Scholar](https://scholar.google.com/citations?user=4WdOLK8AAAAJ&hl=en) for the full list.

## Skills

| Area | Tools |
|---|---|
| **ML and Explainability** | ![PyTorch](https://img.shields.io/badge/PyTorch-24292F?style=flat-square&logo=pytorch&logoColor=2DD4BF) ![PyTorch Geometric](https://img.shields.io/badge/PyTorch_Geometric-24292F?style=flat-square&logo=pyg&logoColor=2DD4BF) ![TensorFlow](https://img.shields.io/badge/TensorFlow-24292F?style=flat-square&logo=tensorflow&logoColor=2DD4BF) ![scikit-learn](https://img.shields.io/badge/scikit--learn-24292F?style=flat-square&logo=scikitlearn&logoColor=2DD4BF) ![modAL](https://img.shields.io/badge/modAL-24292F?style=flat-square) ![SHAP](https://img.shields.io/badge/SHAP-24292F?style=flat-square) ![LIME](https://img.shields.io/badge/LIME-24292F?style=flat-square) ![Captum](https://img.shields.io/badge/Captum-24292F?style=flat-square) |
| **MLOps and Data** | ![MLflow](https://img.shields.io/badge/MLflow-24292F?style=flat-square&logo=mlflow&logoColor=2DD4BF) ![Weights & Biases](https://img.shields.io/badge/Weights_%26_Biases-24292F?style=flat-square&logo=weightsandbiases&logoColor=2DD4BF) ![Optuna](https://img.shields.io/badge/Optuna-24292F?style=flat-square&logo=optuna&logoColor=2DD4BF) ![Jupyter](https://img.shields.io/badge/Jupyter-24292F?style=flat-square&logo=jupyter&logoColor=2DD4BF) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-24292F?style=flat-square&logo=postgresql&logoColor=2DD4BF) ![Neo4j](https://img.shields.io/badge/Neo4j-24292F?style=flat-square&logo=neo4j&logoColor=2DD4BF) |
| **Apps and Infrastructure** | ![OMERO](https://img.shields.io/badge/OMERO-24292F?style=flat-square) ![Argo CD](https://img.shields.io/badge/Argo_CD-24292F?style=flat-square&logo=argo&logoColor=2DD4BF) ![Kustomize](https://img.shields.io/badge/Kustomize-24292F?style=flat-square) ![S3](https://img.shields.io/badge/S3-24292F?style=flat-square) ![Slurm](https://img.shields.io/badge/Slurm-24292F?style=flat-square) ![Flask](https://img.shields.io/badge/Flask-24292F?style=flat-square&logo=flask&logoColor=2DD4BF) ![Streamlit](https://img.shields.io/badge/Streamlit-24292F?style=flat-square&logo=streamlit&logoColor=2DD4BF) ![Gradio](https://img.shields.io/badge/Gradio-24292F?style=flat-square&logo=gradio&logoColor=2DD4BF) ![Docker](https://img.shields.io/badge/Docker-24292F?style=flat-square&logo=docker&logoColor=2DD4BF) ![Kubernetes](https://img.shields.io/badge/Kubernetes-24292F?style=flat-square&logo=kubernetes&logoColor=2DD4BF) ![Ansible](https://img.shields.io/badge/Ansible-24292F?style=flat-square&logo=ansible&logoColor=2DD4BF) ![Keycloak](https://img.shields.io/badge/Keycloak-24292F?style=flat-square&logo=keycloak&logoColor=2DD4BF) ![Locust](https://img.shields.io/badge/Locust-24292F?style=flat-square&logo=locust&logoColor=2DD4BF) ![Git](https://img.shields.io/badge/Git-24292F?style=flat-square&logo=git&logoColor=2DD4BF) ![GitHub](https://img.shields.io/badge/GitHub-24292F?style=flat-square&logo=github&logoColor=2DD4BF) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-24292F?style=flat-square&logo=githubactions&logoColor=2DD4BF) |
| **Languages** | ![Python](https://img.shields.io/badge/Python-24292F?style=flat-square&logo=python&logoColor=2DD4BF) ![Java](https://img.shields.io/badge/Java-24292F?style=flat-square&logo=openjdk&logoColor=2DD4BF) ![C++](https://img.shields.io/badge/C%2B%2B-24292F?style=flat-square&logo=cplusplus&logoColor=2DD4BF) ![C](https://img.shields.io/badge/C-24292F?style=flat-square&logo=c&logoColor=2DD4BF) |

## Tutorials and Notes

- [Introduction to Machine Learning](https://github.com/gozsari/ML-OneDay-Course): a one-day beginner course with hands-on notebooks
- [GitHub Actions](https://github.com/gozsari/GitHub-Actions-Tutorials): first workflow, automated tests and deployment, step by step
- [Single-Cell Data Analysis](https://github.com/gozsari/Single-Cell-Data-Analysis): study notes on single-cell RNA-seq
- [Metabolomics Data Analysis](https://github.com/gozsari/Metabolomics_Data_Analysis): study notes on targeted and untargeted metabolomics

## GitHub Stats

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/stats-dark.svg" />
    <img src="./profile/stats-light.svg" height="180" alt="GitHub activity statistics for gozsari" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/top-langs-dark.svg" />
    <img src="./profile/top-langs-light.svg" height="180" alt="Most used languages across gozsari's repositories" />
  </picture>
</p>

<p align="center"><i>Thanks for stopping by. Feel free to explore my repos or reach out about a collaboration.</i></p>
