## Table of Contents
- [Introduction](#introduction)
- [The template fit use case](#the-template-fit-use-case)
    - [Context of the specific analysis chosen](#context-of-the-specific-analysis-chosen)
    - [The traditional approach](#the-traditional-approach)
- [Benchmarking of traditional approaches](#benchmarking-of-traditional-approaches)
    - [The L2 stage](#the-l2-stage)
    - [Template histogram production and fit](#template-histogram-production-and-fit)
- [Assessment of traditional approaches](#assessment-of-traditional-approaches)
- [Going beyond traditional approaches](#going-beyond-traditional-approaches)
    - [Existing work](#existing-work)
    - [Future milestones](#future-milestones)
- [References](#references)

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

The analysis aims to measure the rate of the ttH(bb) process, in a phase space region where many background processes contribute.
The size of the dataset that needs to be processed for this analysis is large, due to several features: many background processes need to be considered, dedicated simulation samples are used to provide more events in specific regions of phase space, and a lot of systematic uncertainties considered in the analysis are provided as additional simulation samples.

### The traditional approach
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
The [TTHbbAnalysis](https://gitlab.cern.ch/atlasHTop/TTHbbAnalysis/) software is traditionally used, and the relevant part of this software will be called "L2" in the following.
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


## Benchmarking of traditional approaches
This section describes the performance of traditional approaches to the two stages investigated in this use case, L2 and the subsequent template fit.
It is directly related to [issue #12](https://github.com/iris-hep/project-milestones/issues/12).

### The L2 stage
This stage is traditionally performed on batch systems on Tier-3 clusters that belong to the institutes each analyzer works with.
The turnaround time for a full processing of the 15 TB input mostly depends on the available bandwidth with which the inputs are provided, the availability of nodes on the batch system, and the parallelization implemented by the analyzer.

With a moderate parallelization over several hundred jobs, and using a full batch system with 368 cores in Intel Xeon E5-2650 v2 CPUS, it takes around 12 hours to run this stage.
The memory consumption typically does not exceed 1 GB per job, and the real turnaround time is limited by several jobs that take significantly longer than others to run.
These jobs process the largest samples, which can reach up to 1 TB, and do so multiple times for multiple systematic variations.
While it is possible to parallelize further to limit the dataset size processed by each job, the limiting factor in this benchmark is the bandwidth for reading the files from the worker nodes.
In this case, the input dataset is stored locally on the cluster itself.
Additional parallelization does not lead to an overall reduction of real time to wait from launch until completion of the L2 stage.

The steering of L2 for this test is performed with [ttH-offline-wrapper](https://gitlab.cern.ch/alheld/ttH-offline-wrapper).
The [TTHbbAnalysis](https://gitlab.cern.ch/atlasHTop/TTHbbAnalysis/) framework used in this step is ROOT-based and loops over events.

Given the large input dataset size for this step, local storage of it on the cluster used for calculations is not always possible.
As an alternative, the dataset is saved on disks that belong to Tier-2 clusters and then streamed to the jobs running on Tier-3 batch systems.
This typically does not introduce a significant overhead and results in a similar turnaround time.

The time for the L2 stage does depend significantly on the hardware resources available.
The turnaround time for different analyzers with different resources available varies between 6 hours and 2 days.
To enable direct comparisons with future approaches, a set of docker images ([#1](https://gitlab.cern.ch/alheld/tthbbanalysis-l2-image), [#2](https://gitlab.cern.ch/alheld/ttH-offline-wrapper-image)) was developed to enable this traditional approach on the River cluster.

### Template histogram production and fit
This step in the workflow contains two parts, the production of around 10,000 template histograms and the remaining workspace creation and statistical analysis.
[TRExFitter](https://gitlab.cern.ch/TRExStats/TRExFitter) is used for all of the aspects, including some utilities provided in [ttH-offline-wrapper](https://gitlab.cern.ch/alheld/ttH-offline-wrapper).

The production of template fit histograms is the slowest part of this stage.
[TRExFitter](https://gitlab.cern.ch/TRExStats/TRExFitter) is used for simple parallelization of this step across phase space regions.
Further parallelization across samples and systematic uncertainties is possible, but requires a subsequent short post-processing step.
The histogram production with [TRExFitter](https://gitlab.cern.ch/TRExStats/TRExFitter) is performed again via an event loop in ROOT, and the time scales linearly with the amount of events provided from L2.

With a lot of parallelization applied, the time for the histogram production can be brought to around half an hour.
More commonly, this step takes analyzers who did not implement as much parallelization (or are limited by the available cores) between one and multiple hours.
When studying the performance of the fit in additional validation regions, the amount of histograms needed and the time spent producing them can increase by around a factor of 10.
These additional histograms typically do not need to be reproduced frequently.

The workspace creation is not parallelized and takes around 2 minutes.
Many different kinds of fits can be performed without having to alter the workspace, so it is typically not reproduced very often.
A single fit is completed in around 1 minute.
For the evaluation of the impact of systematic uncertainties, four additional fits are needed per nuisance parameter, resulting in a few hundred fits in total.
These are straightforward to parallelize, and thus completed within a few minutes on a batch system.


## Assessment of traditional approaches
This section builds on the benchmarks listed above and discusses the traditional approaches in more detail.
It is directly related to [issue #12](https://github.com/iris-hep/project-milestones/issues/12).

The tools used in the traditional approach, L2 and [TRExFitter](https://gitlab.cern.ch/TRExStats/TRExFitter), are both configured via a declarative configuration file.
It is relatively straightforward to get started with both of them.
For serious use, analyzers do need to add additional tools like [ttH-offline-wrapper](https://gitlab.cern.ch/alheld/ttH-offline-wrapper) to handle parallelization, as sequential processing is prohibitively slow for the full analysis.
Both configuration formats are custom to the frameworks.
Their sharing is easily possible.
The configuration of [TRExFitter](https://gitlab.cern.ch/TRExStats/TRExFitter) depends on the output structure specified in L2, which varies across analyzers.
This complicates a direct comparison of configuration files to check for consistency.
The use of non-standard formats also makes it more difficult to interface with additional tools the analyzers may want to use, necessitating the use of custom parsers.
A common standard format can help here.

Given the turnaround time of L2, it is desirable to limit the amount of times it has to be re-run.
This causes a dilemma: On one hand, filtering out as many events as possible during this stage reduces the time needed to build template histograms in the next step. On the other hand, filtering out too many events means the L2 stage needs to be re-run when details about the event selection change, which can increase acceptance.
Faster processing times for L2 would mitigate this issue.

A faster production of template histograms is desirable, as often times analyzers need to wait for these to perform studies.
It is possible to produce the histograms outside of [TRExFitter](https://gitlab.cern.ch/TRExStats/TRExFitter), which can result in a significantly reduced runtime.
There is no widely established way of doing this, and again a common configuration format can help promote the development of alternative faster ways to produce these histograms.
This is especially crucial for studies that optimize the binning of templates, which require many iterations of histogram production.
A smart grouping of histograms that can be produced together with limited overhead (such as for multiple weight-based varations) could help a lot with speeding up this step.

The time for workspace production and fitting is not a concern in practice.
Digesting of the results tends to take longer than running a fit again with a different configuration.

The main points identified are the following:
- the turnaround time with the traditional approach is a limiting factor,
- the lack of well-defined interfaces to the tools in use and custom configuration formats results in additional work required to efficiently run the the workflow in this analysis use case.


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