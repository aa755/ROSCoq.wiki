# Dependencies
ROSCoq has several specific dependencies. We provide installation instructions for each of them, and the reason why each one is needed.
* Git is needed to download sources. On Ubuntu, git can be installed using `sudo apt-get install git`
* Coq is obviously needed. Recently, several bug-fixes and extensions have been made to Coq's extraction mechanism for Haskell. Please use the tip of the Coq 8.5 branch:  

    `git clone https://github.com/coq/coq.git`  
    `git checkout v8.5`  

    [Optional]To be super safe, please use the exact commit used to test the instructions on this wiki.  
    `git checkout b6d5a9f47634371aa18c6e3159c6bc24203d229f -b roscoq`  

     The following command can be used to install the dependencies of Coq:  
    `sudo apt-get install git ocaml camlp5 liblablgtk2-ocaml-dev liblablgtksourceview2-ocaml-dev`  
     
     Then, compile Coq as follows:
     `cd coq`  
     `./configure`  
     `make -j4` #in the rest of the wiki, replace `-j4` by `-jN` where N is the number of free cores in your computer  
      `sudo make install`  #Consult Coq documentation to do a local install if you don't have root privileges

* [CoRN](http://corn.cs.ru.nl/) and [MathClasses](https://github.com/math-classes/math-classes) respectively provide the theory of real analysis and algebra used in ROSCoq. CoRN itself depends on MathClasses. They don't fully compile in Coq 8.5. However, all files needed by ROSCoq compile, although after a minor fix in my fork. Please follow the instructions below in verbatim.  
    `git clone --recursive git@github.com:aa755/corn.git`  
    `git checkout VCoq8.5`  
