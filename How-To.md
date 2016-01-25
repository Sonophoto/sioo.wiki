This page explains how to use the CLI interface to SiOO.

1. How to build the CLI
2. How to run the CLI
3. How to run demos in the CLI
4. How to use the demos as reference designs.

**We do NOT document Domain Modeling or Production Systems. Sorry.**
**Production Systems** backgrounder:
 Wikipedia has a decent article on "_Production Systems (Computer Science)_" if you need a starting point on what this type of software system is used for and how.
**Suggested Reading** includes:
 _Unified Theories of Cognition_ by Allen Newell (Harvard Press), and 
_The Soar Cognitive Architecture_ by John Laird (MIT Press). 


###HOW TO build the SiOO Libraries and Tools
**If you have not yet been scared off you should be able to to build it by changing into the root of the source tree, then try:**

`./make-sioo`

You may need to 

`chmod u+x make-sioo`

This is a simple sh script that manages the process, it will build the kernel, headers and the cli interface and dump it all into the out directory. There is no install yet. Note that at this time the kernel is built with an autotools

`./configure && make` 

process but the CLI is built with a hand-rolled make file.


###HOW TO run the SiOO Command Line Tools

###HOW-TO run the SiOO Command Line Demos

###HOW-TO use the demos as Reference Designs

