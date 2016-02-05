###HOW-TO use the demos as Reference Designs

**_First:_** 

Using this system requires knowledge of traditional programming in C for a divergent array of machine targets and wikilink: Declarative Programming AKA wikilink: Knowledge Engineering with wikilink: Production Rule Systems. Declarative Programming can be very challenging if you have not had a chance to absorb this way of thinking about problem solving. You can find more info on that here: [Link to OUR Production Rules Page]

**_However:_** 

We believe SiOO is an excellent candidate to help you learn this programming paradigm because it combines important aspects of several programming paradigms including Imperative, Functional and Declarative. The system is fairly stable and able to run **Millions** of consecutive Decision Cycles. Our documentation stays up-to-date alongside code commits. Tutorial info and examples shipped with the first stable version. And it is based on Soar, the quiet 800 pound gorilla in the room with a pedigree that spans most of the history of man's modern quest for machine intelligence.

**_Second:_** 

This is a command line based system that is optimized for the GCC compiler running on GNU/Linux. Our design is optimizing for this target, we have nothing to gain by making it "portable" and in fact much to lose.

**_Third:_** 

SiOO provides you a "Virtual Machine" that runs a rules "program" that you or your team-mate create to model the ability to apply intelligence to solving a problem or set of problems. Next, you choose any language that can call C functions and use it to implement your input and output functions and call SiOO kernel functions to execute your rules on the inputs and generate outputs.

**_Finally:_** 

Also understand that this system SiOO is a curve ball on all of this: THE primary difference is that SiOO is specifically built to interface with external data-streams. So SiOO can be used as a CLI production system to do research problems just like Soar - but - SiOO is an acronym that is saying that the external state(i) and internal working memory(S) are linked in the sense that the State of the system at the end of ANY input cycle IS the state of the external environment. This seems somewhat subtle at first but it directly informs the approach to designing domain rules. If State updates only come in every N cycles then N-1 cycles can be used for elaborations on memory, plugins executing asynchronous tasks, hypothetical reasoning or dropping into a power saving mode and waiting on an interrupt. Different modes can be used, but the default SiOO mode is to:

```
    on_input_get(InputData); // callbacktriggered by an interrupt
        update_working_memory_with(InputData); // Application specific update function using
                                               // API calls into the kernel
        run_until_next_input()                 // Runs until an Operator calls the output function
                                               // or Sleep on OP NO CHANGE impasse
                                               // or Runs until next input interrupt
```
        



If you are the C programmer tasked with connecting the kernel to the outside world, that should be very easy.
Go to the `sioo/cli` directory and read the code. start at main.c. The code in main is written in a sortof Literate Programming style and should quickly show you how to get the API up and running.

Also read commands.c and look specifically at the kernel API call sequence for `toh-demo()` and `counter-demo()`
these functions respectively define their IO callback functions in `sioo/cli/demos/toh.c` and `sioo/cli/demos/counter.c`

Currently the API documentation is still in the C source files for the API. The first file to read is `sioo/kernel/soarapi.c` but also refer to `sioo/kernel/soarkernel.h` for detailed discussions on how the various parts of the system function. Finally you will need (at a minimum) `sioo/kernel/soar_core_api.h`.

Additionally you may find the following headers useful

`sioo/kernel/soar_core_utils.c` These are the Core Utility Functions.

`sioo/kernel/soar_ecore_api.c` This is the Extended Core API (debugging, testing).

`sioo/kernel/soar_ecore_utils.c` This is the Extended Core Utility Functions

`sioo/kernel/debugutils.c` a set of functions that are useful for debugging Production Rules.



#####More Details Coming Soon!
