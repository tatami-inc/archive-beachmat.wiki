# Overview

This package is slightly schizophrenic in that it has two related but otherwise independent facets. The first facet is the R-level code, which defines a S4 container for storing single-cell sequencing data. The second facet is the C++-level API, which allows access to many types of R/BioC matrices. The idea is for developers to store data using the first aspect and access it in native code using the second aspect.

# What do we want in R?

A `SummarizedExperiment` container with single-cell-specific slots.

- a slot to hold a reduced dimension representation (or multiple such representations, e.g., via `SimpleList`).
- a slot to hold information about spike-in transcripts. 

# What do we want in C++?

An easy-to-use API that allows access to numeric/logical/integer data stored in various matrices. Currently we support base matrices, `Matrix`-class objects and `HDF5Matrix` objects. See the vignette for more details.

# What don't we want?

This package should not perform any operations that are not related to data storage or access. Even the lowest level of processing - quality control and normalization - should be left to dependent packages. This is partly to constrain the scope of the package, and also to avoid conflicts of interest when developers of different single-cell packages bang their heads together.
