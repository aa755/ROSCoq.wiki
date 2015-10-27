# Compiling and Running Haskell extracts of ROSCoq software agents

## Fixing and compiling the Haskell Extract
Coq's mechanism for extracting Coq programs to Haskell has some minor imperfections.
The `icreateMoveToLoc.hs` target in the [Makefile](https://github.com/aa755/ROSCoq/blob/master/examples/icreateMoveToLoc/Makefile) illustrates these fixes.
Here, we explain its contents.

### Adding Imports
It is a [known issue](https://coq.inria.fr/bugs/show_bug.cgi?id=4189) with Coq that the generated Haskell file may be missing some imports. One has to manually add the missing imports.
The [script](https://github.com/aa755/ROSCoq/blob/master/src/shim/Haskell/postProcExt.sh) for our example may be a good way to automate this addition.


### Other fixes
When using constructive reals, one function ([Qplus_strext0](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/CoRN.model.structures.Qsec.html#Qplus_strext0)) is known to extract incorrectly to Haskell. Find its definition and in the type declaration, change 
`Prelude.Either () ()` to `Prelude.Either Any Any`


### Adding a main function
We [showed](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/ICreateMoveToLoc.haskellExtraction.html#lab3) how to create programs of type `Node unit` from ROSCoq software agents. When extracted,
these programs will have type `Node ()` in Haskell. The `Node` monad is [defined](https://hackage.haskell.org/package/roshask-0.2.1/docs/Ros-Node.html) in `roshask`, the Haskell bindings for the Robot Operating System. `roshask` provides the function `Ros.Node.runNode` of type `Node () -> IO ()`. It can be used to write a `main` function of type `IO ()`.
[This line](https://github.com/aa755/ROSCoq/blob/master/examples/icreateMoveToLoc/Makefile#L6) adds a main function to the extract of our example.

### Compiling
The result of the above fixes is [known](https://github.com/aa755/ROSCoq/blob/master/examples/icreateMoveToLoc/Makefile#L10) to compile with GHC.

## Running it