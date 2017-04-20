# What this package is

The _beachmat_ package has two complementary aims:

1. To define a S4 container for storing single-cell sequencing data.
2. To define a C++ API for accessing matrix data in native code.

The idea is for package developers to store single-cell data using (1) and access it efficiently using (2). Complex operations can often be more time- or memory-efficient when implemented in native code, which is important for scalability to large single-cell data sets.

# What this package is not

This package should not perform any operations that are not directly related to data storage or access. Even the lowest level of processing (e.g., quality control and normalization) should be left to dependent packages. This is partly to constrain the scope of the package, and also to avoid conflicts of interest when developers of different single-cell packages bang their heads together.