Initial take at ontology:

## Low level tasks

Access to data:
- access to object-level data
- access to event-level data
- access to run-level data

Definition of new data:
- definition of new object-level data
- definition of new event-level data
- definition of new run-level data

Definition of cuts [see user story](https://github.com/iris-hep/as-user-facing/blob/master/sepecify_selection_criteria.md):
- definition of object-level predicate ("cut")
- definition of event-level predicate ("cut")
- definition of run-level predicate ("cut")

Application of cuts [see user story](https://github.com/iris-hep/as-user-facing/blob/master/apply_selection_criteria.md):
- filter by object-level predicate ("cut")
- filter by event-level predicate ("cut")
- filter by run-level predicate ("cut")
- filter by combinations of object-, event-, and run-level predicates

## new files / skims / etc.

- create (logical) collections of objects, events, or runs satisfying predicates
- create (logical) collections of objects, events, or runs with subset of object-, event-, run-level data 
- create (logical) collections of objects, events, or runs appending new object-, event-, run-level data

## Systematics & Data driven backgrounds

- create logical copies of object-level, event-level, or run-level data reflecting some systematic change (eg. energy calibration, identification efficiency, scale factor, correction factor, etc.). 
  - phrased well this can include data-driven backgrounds  

## Histogramming

- definition of histograms

  - see https://github.com/scikit-hep/boost-histogram

- filling of histograms

  - see https://github.com/scikit-hep/boost-histogram

 - convert between histogram representations:

   - see https://github.com/scikit-hep/aghast 

## Plotting 

## Analysis Diagnostics (plots, etc.)



## designing variables via optimization (eg. calibration, cut optimization, and NN training )

[see user story](https://github.com/iris-hep/as-user-facing/blob/master/development-of-ml-jet-tagger.md)

## statistical steps:

### create statistical model for template fit from histogram

[see user story](https://github.com/iris-hep/as-user-facing/blob/master/template-fit.md)

### create statistical model from analytic functions

### create statistical model using machine learning

[eg MadMiner](https://iris-hep.org/projects/madminer.html)

### statistical analysis steps

- validation of statistical mode & diagnostic plots [See collection of user stories](https://github.com/iris-hep/as-user-facing/tree/master/fit-visualization)
  - [correlation matrix](https://github.com/iris-hep/as-user-facing/tree/master/fit-visualization/correlation-matrix.md)
  - [exclusion limit](https://github.com/iris-hep/as-user-facing/tree/master/fit-visualization/exclusion-limits.md)
  - [likelihood scan and contour](https://github.com/iris-hep/as-user-facing/tree/master/fit-visualization/likelihood-scan-and-contours.md)
  - [nuisance parameter effect](https://github.com/iris-hep/as-user-facing/tree/master/fit-visualization/nuisance-parameter-effects.md)
  - [pruning plot](https://github.com/iris-hep/as-user-facing/tree/master/fit-visualization/pruning-plot.md)
  - [pull plot](https://github.com/iris-hep/as-user-facing/tree/master/fit-visualization/pull-plot.md)
	
- statistical procedures for discovery, limits, goodness of fit

## Preservation, Onboarding, Reuse, Reinterpretation

Reinterpretation [see user story](https://github.com/iris-hep/as-user-facing/blob/master/reinterpretation.md)

### capture analysis code in reusable workflow

### publish tables, figures

### publish likelihoods

[see press](https://home.cern/news/news/knowledge-sharing/new-open-release-allows-theorists-explore-lhc-data-new-way)

 
