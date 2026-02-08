# HOW-TO: Demos as Reference Designs

**Background Information**

_This is a terminal command line based system that is optimized for the GCC compiler running on GNU/Linux. Our design is optimizing for this target, we have nothing to gain by making it "portable" and in fact much to lose._

SiOO provides you a "Virtual Machine" that runs a rules "program" that you or your team-mate create to model the ability to apply intelligence to solving a problem or set of problems. Next, you choose any language that can call C functions and use it to implement your input and output functions and call SiOO kernel functions to execute your rules on the inputs and generate outputs.

SiOO implements a wikilink: Declarative Language based on the tradition of OPS5/Soar style Production Rule Systems. Also SiOO throws a curve ball on all of this: THE primary difference is that SiOO is specifically built to interface with external data-streams in an embedded environment. So SiOO can be used as a CLI production system to do research problems just like Soar - but - SiOO is an acronym that is saying that the external state(i) and internal working memory(S) are linked in the sense that the State of the system at the end of ANY input cycle IS the state of the external environment (Think S.subscript(i)OO). This seems somewhat subtle at first but it directly informs the approach to designing domain rules. If State updates only come in every N cycles then N-1 cycles can be used for elaborations on memory, plugins executing asynchronous tasks, hypothetical reasoning or dropping into a power saving mode and waiting on an interrupt. Different modes can be used, but the default SiOO mode is to:

**Big Picture of the Process Loop**

```
PSEUDOCODE:

    on_input_get(InputData);                   // callbacktriggered by an interrupt

        update_working_memory_with(InputData); // Application specific update 
                                               // function using kernel API calls

        run_until_next_input()                 // Runs until 
                                               // an OP calls the output() function
                                               // or Sleep on OP NO CHANGE impasse
                                               // or Runs until next input interrupt
```

**_Big Picture Task Overview:_**

Decompose your problem domain into a declarative model based on the Problem Space Computing Model.Now you have states, operators, inputs and outputs

Write a set of rules that implement your states and operators. 

`sioo/cli/demos/toh.soar`

Write an input function that reads your sensors and uses kernel functions to write these into your agents memory. Also write an output function that uses kernel functions to read your agents memory and write to actuators.

`sioo/cli/demos/toh-demo.h`
`sioo/cli/demos/toh-demo.c`

Write an application that instantiates a soar kernel, creates an agent handle, connects your input and output functions as callback functions to the soar kernel, loads your domain rules and then initiates and controls the running of your rules.

`sioo/cli/main.c`
`sioo/cli/commands.c`

( **NOTE:** toh-demo is only one small part of the CLI executable but the principle remains of the controlling application, however you choose to do that :-)

_Test and repeat until you are satisfied with the results._

**_All Of The Details You Want:_**

If you are the C programmer tasked with connecting the kernel to the outside world, that should be very easy.
Go to the `sioo/cli` directory and read the code starting at `sioo/cli/main.c`. The code in main is written in a sort-of Literate Programming style and should quickly show you how to get the API up and running and how to shut it down cleanly. 

Also review `sioo/cli/commands.c` and look specifically at the kernel API call sequence for `interface_toh_demo()` and `interface_counter_demo()` These functions show how to reset the kernel, load domain rules, connect your input and output functions and setup other callbacks for the kernel.

Finally, study the input and output functions themselves which are in `sioo/cli/demos/toh.c` and `sioo/cli/demos/counter.c`

Currently the API documentation is still in the C source files for the API. The first file to read is `sioo/kernel/soarapi.c` but also refer to `sioo/kernel/soarkernel.h` for detailed discussions on how the various parts of the system function. Finally you will need (at a minimum) `sioo/kernel/soar_core_api.h`.

Additionally you may find the following "APIs" useful

`sioo/kernel/soar_core_utils.c` These are the Core Utility Functions.

`sioo/kernel/soar_ecore_api.c` This is the Extended Core API (debugging, testing).

`sioo/kernel/soar_ecore_utils.c` This is the Extended Core Utility Functions

`sioo/kernel/debugutils.c` a set of functions that are useful for debugging Production Rules.

We will eventually have a purpose built demonstration showing how to setup the kernel, load domain sets, setup callbacks, setup rich input and output, modify runtime parameters, deal with exceptions and close cleanly. Until then, we hope this helps, _and remember if this seems overwhelming - be glad you have this tutorial_ **;-)**