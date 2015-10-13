Welcome to the ROSCoq wiki!
It assumes that you have have read the accompanying [paper](http://www.cs.cornell.edu/~aa755/ROSCoq/ROSCOQ.pdf).
Questions are very welcome. Please create an [issue](https://github.com/aa755/ROSCoq/issues/new).

* [[Installation]]
    + [Dependencies](../wiki/Installation#Dependencies)
    + [Installing ROSCoq](../wiki/Installation#installing-roscoq)
* Tutorial (explanations in natural language will be added)
    + [Specification](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/iCreateMoveToLoc.html#rllllfjkfhsdakfsdakh)
        * [Physical model](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/ROSCOQ.robots.icreate.html#iCreate)
        * [Agents (Nodes)](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/iCreateMoveToLoc.html#locNode)
           - [Hardware agents](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/ROSCOQ.robots.icreate.html#HwAgent)
           - [Software agents](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/iCreateMoveToLoc.html#SwProcess)
    + [Proving Properties](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/iCreateMoveToLoc.html#Ev3Y')
    + [Running the Software Agents](https://github.com/aa755/ROSCoq/blob/master/examples/Makefile#L8)
        - [Providing ROS-specific implementation details](http://www.cs.cornell.edu/~aa755/ROSCoq/coqdocnew/icreateMoveToLocExt.html#TopicRosHaskImplementable)
        - [Extracting software agents to Haskell and running them](https://github.com/aa755/ROSCoq/blob/a80f8323dd71c93ba750acb83bffeb3111af0bee/examples/icreateMoveToLocExt.v#L99).
* Extending ROSCoq
    * Exporting effectful Haskell functions to Coq