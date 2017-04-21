# Defining the `SingleCellExperiment` class

As the name suggests, the `SingleCellExperiment` class will store single-cell data. It will inherit from the `SummarizedExperiment` class, which is widely used for storing summarized sequencing data (e.g., gene-level or window-level counts, gene-level expression values). This will support storage of different types of data via the `assays` slot, including raw counts, normalized expression values, etc., as well as storage of metadata associated with the genes, cells or the experiment. 

The class definition will include the additional slots:

- `reducedDim`: A `SimpleList` object containing coordinates of cells in low-dimensional space. Each element of this object is a matrix of coordinates from a different type of dimensionality reduction, e.g., PCA, _t_-SNE or diffusion map. Each matrix should have number of columns equal to the number of cells, which is preserved by subsetting and enforced by validity checks.
- `version`: A character vector slot specifying the package version used to construct the object. This is necessary in case we change the recommended fields between package versions. If we do, we can modify the validity methods to throw upon encountering an old object, thus forcing users to upgrade their objects to use the new fields (by calling an appropriate `upgrade` function).

# Defining additional methods

## Specifying spike-in transcripts

In most analyses, spike-ins need to be handled separately from endogenous genes, e.g., during normalization. This requires a flag indicating which rows correspond to spike-in transcripts. A logical vector can be added to a field of the `rowData` to achieve this without the need for an extra slot.

However, we would like to standardize the name of the field so as to standardize access by downstream functions. We propose to define the following methods:

- `isSpike(x, type="Y") <- y` will set `rowData(x)$is_spike_Y` to the logical vector `y`, and will add `"Y"` to `metadata(y)$spike_names`. Integer and character vectors can also be coerced into logical vectors.
- `isSpike(x, type="Y")` will return `rowData(x)$is_spike_Y`. If `type=NULL`, the union of all vectors named by  `metadata(y)$spike_names` will be returned, e.g., if there is more than one spike-in set.

## Manipulating `reducedDim`

This should be fairly obvious - getter or setter functions for the `reducedDim` slot (or elements within it). We can implement `reducedDim(x, type)` to return or set the matrix associated with dimensionality reduction method `type`, and `reducedDims(x)` to get or set the entire slot.

## Extracting size factors

Size factors are widely used for normalization, so it's useful to have methods to set or get them. A set of size factors will contain one value for each cell, so it is natural to store these in the `colData` of the object. To standardize the name of the field, we propose to define a method `sizeFactors(x, type="Y")`, which will get/set `colData(x)$size_factor_Y`. If `type=NULL`, the method will instead get/set `colData(x)$size_factor`. The use of `type` allows multiple types of size factors to be stored, e.g., for separate normalization of spike-in transcripts.

# Anti-thoughts

- Spike-in concentrations aren't as commonly used in data analysis, but we can accommodate them as a numeric vector in the `rowData`. Entries for all non-spike-in rows are simply set to `NA`. Not clear if we need an explicit method for this.
- It would seem neater to have _all_ spike-in data stored in a separate slot, including counts, normalized expression, log-expression, and row/column metadata. The problem is that it is difficult to synchronize assay types between the spike-in slot and the main class. Operations that add/delete assay types in the main class have to be repeated on the spike-in slot; it is not clear how this can be guaranteed, other than throwing validity errors. Subsetting on spike-in rows also becomes difficult because you need to reach inside the object.