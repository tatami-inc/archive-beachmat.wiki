# Notes to self

To generate `Makevars.win`, we can just do something like:

```sh
cat Makevars | sed "s/=\`/=\$\(shell /" | sed "s/\`/)/" | sed "s/\.so/.dll/" | \
   sed "s/libbeachmat.a libbeachmat.dll/libbeachmat.dll/" | \
   grep -v "libbeachmat.a" > Makevars.win
```