#Using the SiOO Production Rule System

###How to build the CLI:

https://github.com/Sonophoto/sioo/wiki/HOW-TO-Build-SiOO

###How to run the CLI:

https://github.com/Sonophoto/sioo/wiki/HOW-TO-Run-SiOO

###How to run demos in the CLI:

https://github.com/Sonophoto/sioo/wiki/HOW-TO-Demo-SiOO

###How to use the demos as reference designs:

https://github.com/Sonophoto/sioo/wiki/HOW-TO-Use-Embedded-SiOO

**We do NOT document Domain Modeling or Production Systems. Sorry.**

**Production Systems** backgrounder:

 Wikipedia has a decent article on "_Production Systems (Computer Science)_" if you need a starting point on how these types of software systems are used to model intelligent behaviour.

**Suggested Reading** includes:

 _Unified Theories of Cognition_ by Allen Newell (Harvard Press), and
 
_The Soar Cognitive Architecture_ by John Laird (MIT Press). 

###HOW TO build the SiOO Libraries and Tools
First, if you look in the `out` directory you will find a set of static libraries with headers and prebuilt elf executables that should run on any GNU/linux libc based system. You should be able to to build SiOO on any GNU/Linux development system by changing into the root of the source tree, and trying:

`./make-sioo`

You may need to 

`chmod u+x make-sioo`

This is a simple sh script that manages the process, it will build the kernel, headers and the cli interface and dump it all into the out directory. There is no install yet. 

**Note** that at this time the kernel is built with an autotools `./configure && make` process but the CLI is built with a hand-rolled make file. 

**Note** to use the demos, please change into the `[root]/sioo/cli` directory and then run `sioo` from that directory. At this time the command shell is very dumb and will not find the domain knowledge that goes with the demos if you do not follow these steps (#irony).

###HOW TO run the SiOO Command Line Tools

try typing `help` in the CLI

#####More Details Coming Soon!

###HOW-TO run the SiOO Command Line Demos

Note that you need to change to the build directory of the CLI system, and then run `sioo` from that directory or the system won't find the demos. (this hassle is a listed bug, yes, its simple, but its complicated too ;-).

**Missionaries and Cannibals Puzzle**
There is a demo for the Missionaries and Cannibals puzzle that comes as a binary rete network dump. Again, starting in the sioo/cli directory, run `./SiOO` (start fresh from scratch) and try `rete-net -load agents/mac.rete` once it is loaded you can then run it, try 100 Decision Cycle groups: `run 100` run this command 3 to 7 times (it varies) to see the system solve the problem. Notice that it takes hundreds of steps. To watch it run straight through, try `init-soar` to reset the system and then do `run` by itself. The system will blaze through the puzzle leaving a trail of steps. 

**Using Intelligence and Learning**
Lets turn on the actual learning system, "chunking" and see what happens. try `learn -on`. Next type `learn` you should see a statement that says _learn -on_. Lets reinitialize the system to start all over from scratch with `init-soar`, now we are ready for the next step.

Learning changes the entire game in these toy domains. Now lets run the MaC simulation with learning on, try `run 100` you may or may not have to type it again. Note how many Decision Cycles(DC) it took to solve the problem. Now type `init-soar` again and do `run`. There is the magic number; once this domain is fully chunked, the system has found and remembered a set of rules that solves this configuration in optimal execution time.

**Other Demos**
Restart SiOO from scratch again, just to be sure we clear everything (This IS Alpha software). At the command line you can do either of these:

`counter-demo` and `toh-demo`

Next you will try `run 1` and then repeat that to see these demonstrations perform their tasks. Remember you can use any number after `run` and no number at all to run until completed. 

###HOW-TO use the demos as Reference Designs

Go to the `cli` directory and read the code. start at main.c. This is terrible advice, but the best available at this time.

#####More Details Coming Soon!

