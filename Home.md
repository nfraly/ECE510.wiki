# Welcome to the Nathan Fraly's ECE510 wiki!  

The LLM I will be using for Week 1 is ChatGPT. It is free, powerful, and we have precedent from the Johns Hopkins paper in the efficacy of the model.  

## Week 1 CodeFest, Challenge #4  

This challenge is to recreate the work of the Johns Hopkins paper, generating a LIF based network through co-design. Because only their original prompts were provided, tuning-prompts will be catered to recreate the results in functionality. 

### [Attempt 1](https://github.com/nfraly/ECE510/blob/main/Challenge4Code/lif_neuron_transcript_complete_verbatim.txt) and [results](https://github.com/nfraly/ECE510/tree/main/Challenge4Code):

There were some minor syntax issues, but nothing major. The original paper mistakenly asked for verilog, expecting pre-2005 verilog standard syntax. With this in mind, some of the syntax issues they noticed were not true syntax issues, as SystemVerilog subsumed Verilog in the 2005 standard. Such syntax errors will not be corrected in my attempts. I did notice, however, that variable renaming is not as simple for ChatGPT as I expected. Due to screen size and time constraints, there were some variables/nets that were renamed and some that weren't on certain prompts, forcing me to start from scratch or manually intervene in the coding process. I chose to restart from scratch after the CodeFest time was up, instead prompting chatGPT to continue down the process to get a better idea of what prompts produced better results.

### Attempt 2:


## Week 2, Challenge 6

This challenge is to implement a perceptron with two inputs and a sigmoid activation function, then use the learning rule to become NAND and XOR logic functions. I started by co-designing a simple neuron with 2 inputs using a sigmoid activation function, found [here](linkHereLater). 