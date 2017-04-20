# What this package is

The _beachmat_ package has two complementary aims:

1. To define a S4 container for storing single-cell sequencing data. This will improve interoperability between packages that perform analysis of these data.
2. To define a C++ API for accessing matrix data in native code. This will support a variety of matrix types (e.g., sparse or file-backed matrices) in a consistent manner.

The idea is for package developers to store single-cell data using (1) and access it using (2). This is motivated by the increasing size of single-cell data sets. Complex operations are often more time- or memory-efficient when implemented in native code, improving the scalability of the data analysis.

# What this package is not

This package should not perform any operations that are not directly related to data storage or access. Even the lowest level of processing (e.g., quality control and normalization) should be left to dependent packages. This is partly to constrain the scope of the package, and also to avoid conflicts of interest when developers of different single-cell packages bang their heads together.