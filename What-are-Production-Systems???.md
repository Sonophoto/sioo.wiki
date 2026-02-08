## Production Systems Background:

Wikipedia has a decent article on "_Production Systems (Computer Science)_" which are software based rule processing architectures used to model intelligent behaviour. "_Production Systems_" are rather different from "_Expert Systems_" though they have common characteristics.

https://en.wikipedia.org/wiki/Production_system_%28computer_science%29

**Production (Rule) Systems** are one way of doing "_Knowledge Engineering_" which is the discipline of translating human task knowledge into machine readable "_domain knowledge_" over a "_data model_":

https://en.wikipedia.org/wiki/Knowledge_engineering

**Cognitive Architectures** are machines that implement this engineered knowledge according to a problem model. In Soar and SiOO this is the PSCM (Problem Space Computing Model)[1]. Variations in the underlying theory of the problem model lead to architectures that are specialized for applications, hardware, or scientific theories of human cognition. This pattern creates great variety in cognitive architectures:

http://cogarch.org/index.php/Main_Page

#### Declarative Programming

Declarative Programming is a method of programming that specifies states and rules for changing states but relies on the language architecture to provide sequencing of operations based on system state. There are initial states, there are sub-states, and there are end state(s) and there are rules that can change the initial state to a sub-state and from the initial state to an end state. OPS5, Soar and SiOO all match this pattern.

Note: the wiki-pda article on Declarative Programming is awful.

#### Expert Systems vs. Production Systems

Prolog, OPS5, Soar, and SiOO are all declarative languages, the real difference in these languages is the architectures. Prolog is an "Expert System" that solves problems by generating proofs from logical statements and constraints. This makes an excellent tool for implementing "Business Rules" and constraint based configuration of discrete systems. 

OPS5, Soar and SiOO are "Production Systems" that solve problems by performing search in a problem domain. Production systems can learn new rules during execution that can completely change the solution path from one solution to the next for the same problem. This makes a system that can be highly adaptable given a well formed set of rules, transparent states and uncertain inputs.

**Suggested Reading** includes:

 _Rule Based Programming with OPS5_ by Thomas A. Cooper and Nancy Wogrin (Morgan Kaufmann)

http://www.amazon.com/Rule-Based-Programming-With-Ops-5/dp/0934613516/

 _Unified Theories of Cognition_ by Allen Newell (Harvard Press),

http://www.amazon.com/Unified-Theories-Cognition-William-Lectures/dp/0674921011/

[1] 
_The Soar Cognitive Architecture_ by John Laird (MIT Press).

http://www.amazon.com/Soar-Cognitive-Architecture-John-Laird/dp/0262122960/

