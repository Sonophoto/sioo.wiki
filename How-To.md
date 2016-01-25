#Using the CLI interface to SiOO.

1. How to build the CLI
2. How to run the CLI
3. How to run demos in the CLI
4. How to use the demos as reference designs.

**We do NOT document Domain Modeling or Production Systems. Sorry.**

**Production Systems** backgrounder:

 Wikipedia has a decent article on "_Production Systems (Computer Science)_" if you need a starting point on how these types of software systems are used to model intelligent behaviour.

**Suggested Reading** includes:

 _Unified Theories of Cognition_ by Allen Newell (Harvard Press), and
 
_The Soar Cognitive Architecture_ by John Laird (MIT Press). 

###HOW TO build the SiOO Libraries and Tools
You should be able to to build SiOO on any GNU/Linux system by changing into the root of the source tree, then try:

`./make-sioo`

You may need to 

`chmod u+x make-sioo`

This is a simple sh script that manages the process, it will build the kernel, headers and the cli interface and dump it all into the out directory. There is no install yet. Note that at this time the kernel is built with an autotools `./configure && make` process but the CLI is built with a hand-rolled make file. **NOTE** to use the demos, please change into the `[root]/sioo/cli` directory and then run `sioo` from that directory. At this time the command shell is very dumb and will not find the domain knowledge that goes with the demos if you do not follow these steps (#irony).

###HOW TO run the SiOO Command Line Tools

###HOW-TO run the SiOO Command Line Demos

###HOW-TO use the demos as Reference Designs

