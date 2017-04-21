# Aim

Here, we are treating matrices as data containers only. The API will provide methods for extracting data by rows or columns, or for single entries, or possibly for blocks. We don't consider them as linear systems, so we won't be supporting relatively complex operations like matrix multiplication or decomposition. If you want them, do them in R or code them yourself.

# What we currently need

- Someone who is better at writing `configure.ac` scripts, if we need to rely on `libhdf5_cpp` being installed in some place visible to the linker.
- Alternatively, rewriting _rhdf5_ to provide C++ libraries and headers that can be linked against, which would allow us to avoid the need to write `configure` scripts completely.
- Someone who can write and test `Makevars.win` on a Windows machine.
