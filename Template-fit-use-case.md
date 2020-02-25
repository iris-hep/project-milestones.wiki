## Introduction
The Analysis Systems milestone _Collect and curate example analysis use cases with some existing reference implementation_ described in [issue #3](https://github.com/iris-hep/project-milestones/issues/3) resulted in the following set of four benchmark examples of analysis workflows:
- Z-peak
- CMS OpenData Higgs demo
- Template fit
- Preservation, recast, reinterpretation

The milestone _Benchmarking and assessment of existing analysis systems_ described in [issue #12](https://github.com/iris-hep/project-milestones/issues/12) examines these use cases more closely.
This page collects the relevant information regarding the third example use case, the **template fit**.

Many of the links provided on this page point to ATLAS-internal information, which requires ATLAS credentials to access.

## The template fit use case
This section describes the context of the analysis use case and the traditional approach used.

### Context of the specific analysis chosen
The analysis chosen for benchmarking purposes is a search performed with the ATLAS experiment for Higgs boson production in association with top quark pairs, with at least one lepton from the top quark pair decay and Higgs boson decays to bottom quark pairs.
A previous analysis performed with 36.1 fb<sup>-1</sup> of LHC data is published in [Phys. Rev. D 97, 072016 (2018)](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.97.072016).
The benchmark use case extends this dataset to 139 fb<sup>-1</sup>.
The analysis aims to measure the rate of the _signal_ ttH(bb) process, in a phase space region where many _background_ processes contribute.
The size of the dataset that needs to be processed for this analysis is large, due to several features: many background processes need to be considered, dedicated simulation samples are used to provide more events in specific regions of phase space, and a lot of systematic uncertainties considered in the analysis are provided as additional simulation samples.

### The existing approach
The analysis can be divided into three major steps:
- DAOD to ntuple conversion
- ntuple to ntuple processing ("L2")
- Template histogram production and statistical analysis

The input dataset for the first step is centrally produced for use of many different ATLAS analyses. It slightly exceeds 1 PB in size.

#### DAOD to ntuple
The conversion of the centrally provided DAODs to ntuples is performed on the grid, and can take up to multiple weeks.
The resulting output is used by many analyzers across multiple different analyses.
This part of the analysis workflow is not part of the benchmark of the template fit use case.
It is performed with the [AnalysisTop](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/TopxAODStartGuideR21) software and the [TTHbbAnalysis](https://gitlab.cern.ch/atlasHTop/TTHbbAnalysis/) framework.
The input dataset size in this step is slightly above 1 PB, and the resulting output around 15 TB.

#### ntuple to ntuple ("L2")
The second step in the workflow is the first part of the template fit use case for benchmarking.
This step takes the centrally produced dataset from the previous step as input, and produces an output of typically several hundred GB in size.
The [TTHbbAnalysis](https://gitlab.cern.ch/atlasHTop/TTHbbAnalysis/) software is traditionally used, and will also be called "L2" in the following.
Analyzers steer L2 in various ways.
One approach for steering is [ttH-offline-wrapper](https://gitlab.cern.ch/alheld/ttH-offline-wrapper).
The operations performed at the L2 stage include the following:
- Event filtering, to only retain events needed for subsequent statistical analysis,
- Calculation of normalization weights, such that the total sum of weights in simulated samples matches the predicted cross-section of the sample,
- Evaluation of quantities like MVAs used in the subsequent statistical analysis,
- Optional re-calibration if possible and needed, which can be faster than re-running the full DAOD to ntuple conversion again.

#### Template histograms, statistical analysis
The output of L2 forms the input to the production of template fit histograms with [TRExFitter](https://gitlab.cern.ch/TRExStats/TRExFitter).
Histograms are needed for each sample in each sample in each region of phase space under each systematic variation, which results in a number of histograms needed of the order of 10,000.
[TRExFitter](https://gitlab.cern.ch/TRExStats/TRExFitter) then builds a [HistFactory](https://cds.cern.ch/record/1456844/) workspace by combining these templates together to form the statistical model.
This workspace is used for subsequent statistical analysis.
The total size of the template histograms produced is around 10-100 MB.


## Benchmarking


## Limitations of traditional approaches


## Going beyond traditional approaches
This section provides an overview of existing exploratory work related to this analysis use case, as well as upcoming related material.

### Existing work
The milestone _Translate analysis examples into new specifications, provide feedback, iterating as necessary_ described in [issue #10](https://github.com/iris-hep/project-milestones/issues/10) provided a first look at the use of new specifications and software to perform the same analysis use cases.
This github issue together with the [Template fit workflows](https://github.com/alexander-held/template-fit-workflows) repository contain an initial exploration of the use of [FAST-HEP](http://fast-hep.web.cern.ch/fast-hep/) and [pyhf](https://github.com/scikit-hep/pyhf) for various parts of the workflow.
The translation of the custom [TRExFitter](https://gitlab.cern.ch/TRExStats/TRExFitter) configuration file format into YAML and JSON is explored in [TRExFitter config translation](https://github.com/alexander-held/TRExFitter-config-translation).
An exploration of the use of [ServiceX](https://github.com/ssl-hep/ServiceX) to provide histograms for [TRExFitter](https://gitlab.cern.ch/TRExStats/TRExFitter) is performed in [ServiceX for TRExFitter](https://github.com/kyungeonchoi/ServiceXforTRExFitter).

### Future milestones
Work related to this template fit use case will continue towards the milestone _Benchmarking and assessment of prototype analysis system components_ described in [issue #17](https://github.com/iris-hep/project-milestones/issues/17).
This milestone will continue the exploratory work from [issue #10](https://github.com/iris-hep/project-milestones/issues/10) and compare the results achieved to those from [issue #12](https://github.com/iris-hep/project-milestones/issues/12), which studies traditional methods.


## References
- ttH(bb) publication with 36.1 fb<sup>-1</sup> of ATLAS data
    - [Phys. Rev. D 97, 072016 (2018)](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.97.072016), [arXiv:1712.08895](https://arxiv.org/abs/1712.08895)
- Related milestones
    - Collect and curate example analysis use cases with some existing reference implementation: [issue #3](https://github.com/iris-hep/project-milestones/issues/3)
    - Benchmarking and assessment of existing analysis systems: [issue #12](https://github.com/iris-hep/project-milestones/issues/12)
    - Translate analysis examples into new specifications, provide feedback, iterating as necessary [issue #10](https://github.com/iris-hep/project-milestones/issues/10)
    - Benchmarking and assessment of prototype analysis system components: [issue #17](https://github.com/iris-hep/project-milestones/issues/17)
- Software - traditional approach
    - [AnalysisTop](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/TopxAODStartGuideR21)
        - Docker image: [AnalysisTop base image](https://hub.docker.com/r/atlas/analysistop)
    - [TTHbbAnalysis](https://gitlab.cern.ch/atlasHTop/TTHbbAnalysis/)
        - Docker image: [AnalysisTop, TTHbbAnalysis, required software for grid credentials](https://gitlab.cern.ch/alheld/tthbbanalysis-l2-image)
    - [ttH-offline-wrapper](https://gitlab.cern.ch/alheld/ttH-offline-wrapper)
        - Docker image: [all of the above plus ttH-offline-wrapper](https://gitlab.cern.ch/alheld/ttH-offline-wrapper-image)
    - [TRExFitter](https://gitlab.cern.ch/TRExStats/TRExFitter)
- Software - exploration
    - [Template fit workflows](https://github.com/alexander-held/template-fit-workflows)
    - [FAST-HEP](http://fast-hep.web.cern.ch/fast-hep/)
    - [pyhf](https://github.com/scikit-hep/pyhf)
    - [TRExFitter config translation](https://github.com/alexander-held/TRExFitter-config-translation)
    - [ServiceX](https://github.com/ssl-hep/ServiceX)
    - [ServiceX for TRExFitter](https://github.com/kyungeonchoi/ServiceXforTRExFitter)
- Additional material
    - [HistFactory](https://cds.cern.ch/record/1456844/)