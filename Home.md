Welcome to the ROSCoq wiki!
It assumes that you have have read the accompanying [paper](http://www.cs.cornell.edu/~aa755/ROSCoq/ROSCOQ.pdf).
Questions are very welcome. Please create an [issue](https://github.com/aa755/ROSCoq/issues/new).

* [[Installation]]
    + [Dependencies](../wiki/Installation#Dependencies)
    + [Installing ROSCoq](../wiki/Installation#installing-roscoq)
* Tutorial (more explanations in natural language will be added)
    + [Specification of a robot](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/ROSCOQ.robots.icreate.html)
    + [Specification of a cyber-physical system](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/ICreateMoveToLoc.spec.html)
    + [Proving properties](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/ICreateMoveToLoc.correctness.html)
    + Running the software agents
        - [Generating Coq types for message types of the Robot Operating System (ROS)](https://github.com/aa755/ROSCoq/blob/master/examples/icreateMoveToLoc/manifest.xml)
        - [Providing implementation details, and extracting to Haskell](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/ICreateMoveToLoc.haskellExtraction.html)
        - [Compiling and running the Haskell program](../wiki/Running)
* Extending ROSCoq
    * Exporting effectful Haskell functions to Coq