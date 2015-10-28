# Dependencies
ROSCoq has several specific dependencies. We provide installation instructions for each of them, and the reason why each one is needed.
* OS: We recommend Ubuntu 14.04 LTS, especially if you wish to run ROSCoq programs on robots. 
* Git is needed to download sources. Scons is needed to build ROSCoq. On Ubuntu, these can be installed using:  
    `sudo apt-get install git scons`  
* Coq is obviously needed. Recently, several bug-fixes and extensions have been made to Coq's extraction mechanism for Haskell. Please use the tip of the Coq 8.5 branch:  

    `git clone https://github.com/coq/coq.git`  
    `cd coq`  
    `git checkout v8.5`  

    [Optional] To be super safe, please use the exact commit used to test the instructions on this wiki.  
    `git checkout b6d5a9f47634371aa18c6e3159c6bc24203d229f -b roscoq`  

     The following command can be used to install the dependencies of Coq:  
    `sudo apt-get install ocaml camlp5 liblablgtk2-ocaml-dev liblablgtksourceview2-ocaml-dev`  
     
     Then, compile Coq as follows:  
     `./configure`  
     `make -j4` #in the rest of the wiki, replace `-j4` by `-jN` where N is the number of free cores in your computer  
      `sudo make install`  #Consult Coq documentation to do a local install if you don't have root privileges

* [CoRN](http://corn.cs.ru.nl/) and [MathClasses](https://github.com/math-classes/math-classes) respectively provide the theory of real analysis and algebra used in ROSCoq. CoRN itself depends on MathClasses. They don't fully compile in Coq 8.5. However, all files needed by ROSCoq compile, although after a minor fix in my fork. ROSCoq comes with a script to download and compile the right versions of these libraries.  

The dependencies below are only needed if you wish to run ROSCoq programs on robots.
* [ROS](http://www.ros.org) (Robot Operating System) is needed to be able to control actual robots. Please follow the instructions [here](http://www.cs.cornell.edu/~aa755/ROSCoq/installROS.html). If you do not have an [iRobot Create](http://www.irobot.com/About-iRobot/STEM/Create-2.aspx), skip the section on testing the robot. Note that these instructions install the [Indigo](http://wiki.ros.org/indigo) version of ROS, which is the latest LTS version. The latest version, Jade, does not yet have drivers for iRobot Create.
* ROSCoq include my fork of [roshask](https://github.com/acowley/roshask) as a submodule. roshask provides Haskell bindings for ROS. After extraction to Haskell, ROSCoq programs call roshask functions to interact with ROS. You can install the dependencies of roshask as follows:  
    `sudo apt-get install haskell-platform libcrypto++-dev libssl-dev`  
This fork of roshask also [builds Coq types](https://github.com/aa755/ROSCoq/wiki/Coq-types-for-ROS-messages) for [ROS message types](http://wiki.ros.org/msg), and directives to extract them to their Haskell counterparts.  

# Installing ROSCoq
    git clone --recursive https://github.com/aa755/ROSCoq.git
    cd ROSCoq/
Please open installDependencies.sh and replace `-j2` accordingly. This is optional but important because the next step, which downloads and compiles CoRN and MathClasses, takes a long time (several hours on a single core). But it is extremely parallelizable. You will see some errors. This should not be a problem.  
`bash -x installDependencies.sh`  
Now, compile ROSCoq itself:  
`scons -j2 -k`

## Installing our `roshask` fork
Now you are ready to develop robotic progams and their proofs of correctness in Coq.
Our tutorial can help you get started.
You can skip the steps below if you don't intend run those programs on actual robots.  
`cd roshask`  
`cabal update`  
`cabal install -j2 --force-reinstalls`  

You also need to set 3 environment variables. So that roshask can correctly compile the Coq files it produces.  Please replace `~` by the place where you cloned ROSCoq.  
`export COQ_ROSCOQ_PHYSICAL=~/ROSCoq/src/`  
`export COQ_CoRN_PHYSICAL=~/ROSCoq/dependencies/corn/`  
`export COQ_MathClasses_PHYSICAL=~/ROSCoq/dependencies/corn/math-classes/src/`  
You should add the above three lines to `~/.bashrc` and then execute `source ~/.bashrc`


