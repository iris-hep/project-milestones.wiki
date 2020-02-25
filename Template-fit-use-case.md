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
### Context of the specific analysis chosen
### The existing approach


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
