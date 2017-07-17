# Notes to self

To generate `Makevars.win`, we can just do something like:

```sh
cat Makevars | sed "s/=\`/=\$\(shell /" | sed "s/\`/)/" | sed "s/\.so/.dll/" | \
   sed "s/libbeachmat.a libbeachmat.dll/libbeachmat.dll/" | \
   sed "s/PKG_LIBS=\$(RHDF5LIB_LIBS)/PKG_LIBS=\$(RHDF5LIB_LIBS)\\nPKG_LIBS+=\$(shell \${R_HOME}\/bin\/R CMD config --ldflags)/" | \
   sed "s/-o \$@/-s -static-libgcc -o \$@/" |\
   grep -v "libbeachmat.a" > Makevars.win
```