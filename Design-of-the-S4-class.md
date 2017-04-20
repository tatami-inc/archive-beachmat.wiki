# Defining the `SingleCellExperiment` class

As the name suggests, the `SingleCellExperiment` class will store single-cell data. It will inherit from the `SummarizedExperiment` class, which is widely used for storing summarized sequencing data (e.g., gene-level or window-level counts, gene-level expression values). This will support storage of different types of data via the `assays` slot, including raw counts, normalized expression values, etc. The class will also support storage of metadata associated with the genes, cells or the entire experiment. 

The class definition will include the additional slots:

- `reducedDim`: A `SimpleList` object containing coordinates of cells in low-dimensional space. Each element of this object is a matrix of coordinates from a different type of dimensionality reduction, e.g., PCA, _t_-SNE or diffusion map. Each matrix should have number of columns equal to the number of cells, which is enforced by validity checks.

# Defining additional methods

## Specifying spike-in transcripts

In most analyses, spike-ins need to be handled separately from endogenous genes, e.g., during normalization. This requires a flag indicating which rows correspond to spike-in transcripts. A logical vector can be added to a field of the `mcols` to achieve this without the need for an extra slot.

However, we would like to standardize the name of the field so as to standardize access by downstream functions. We propose to define the following methods:

- `isSpike(x, type="Y") <- y` will set `mcols(x)$is_spike_Y` to the logical vector `y`, and will add `"Y"` to `metadata(y)$spike_names`. Integer and character vectors can also be coerced into logical vectors.
- `isSpike(x, type="Y")` will return `mcols(x)$is_spike_Y`. If `type=NULL`, the union of all vectors named by  `metadata(y)$spike_names` will be returned, e.g., if there is more than one spike-in set.






