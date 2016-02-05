###HOW-TO use the demos as Reference Designs

**_First:_** 

Understand that using this system requires knowledge of traditional programming in C for a divergent array of machine targets and wikilink: Declarative Programming AKA wikilink: Knowledge Engineering with wikilink: Production Rule Systems. Declarative Programming can be very challenging if you have not had a chance to absorb this way of thinking about problem solving. You can find more info on that here: [Link to OUR Production Rules Page]

**_However:_** 

We believe SiOO is an excellent candidate to help you learn this programming paradigm because it combines aspects of important aspects of several paradigms including Imperative, Functional and Declarative. The system is fairly stable and able to run **Millions** of Decision Cycles. Our documentation stays up-to-date alongside code commits. Tutorial info and examples shipped with the first stable version. And it is based on Soar, the quiet 800 pound gorilla in the room with a pedigree that spans most of the history of man's modern quest for machine intelligence.

**_Second:_** 

This is a command line based system that is optimized for the GCC compiler running on GNU/Linux. Our design is optimizing for this target, we have nothing to gain by making it "portable" and in fact much to lose.

**_Third:_** 

SiOO provides you a "Virtual Machine" that runs a rules "program" that you or your team-mate create to model the ability to apply intelligence to solving a problem or set of problems. 

**_Finally:_** 

Also understand that this system SiOO is a curve ball on all of this: THE primary difference is that SiOO is specifically built to interface with external datastreams. So SiOO can be used as a CLI production system to do research problems just like Soar - but - SiOO is an acronym that is saying that the external state(i) and internal working memory(S) are linked in the sense that the State of the system at the end of ANY input cycle IS the state of the external environment. This seems somewhat subtle at first but it directly informs the approach to designing domain rules. If State updates only come in every N cycles then N-1 cycles can be used for hypothetical reasoning or dropping into a power saving mode and waiting on an interrupt. Different modes can be used, but the default SiOO mode is to:

```
    on_input_get(InputData); // callbacktriggered by an interrupt
        update_working_memory_with(InputData); // Application specific update function using
                                               // API calls into the kernel
        run_until_next_input()                 // Runs until next input interrupt and can
                                               // Runs until an Operator call the output function
                                               // sleep on OP No Change impasse
```
        



If you are the C programmer tasked with connecting the kernel to the outside world, that should be very easy.
Go to the `sioo/cli` directory and read the code. start at main.c.

Also read commands.c and look specifically at the kernel API call sequence for toh-demo() and counter-demo()
these functions define their IO callback functions in `sioo/cli/demos/toh

#####More Details Coming Soon!
