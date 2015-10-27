# Compiling and Running Haskell extracts of ROSCoq software agents

## Fixing and compiling the Haskell Extract
Coq's mechanism for extracting Coq programs to Haskell has some minor imperfections.
The `icreateMoveToLoc.hs` target in the [Makefile](https://github.com/aa755/ROSCoq/blob/master/examples/icreateMoveToLoc/Makefile) illustrates these fixes.
Here, we explain its contents.

### Adding Imports
It is a [known issue](https://coq.inria.fr/bugs/show_bug.cgi?id=4189) with Coq that the generated Haskell file may be missing some imports. One has to manually add the missing imports.
The [script](https://github.com/aa755/ROSCoq/blob/master/src/shim/Haskell/postProcExt.sh) for our example may be a good way to automate this addition.


### Other fixes



## Running it