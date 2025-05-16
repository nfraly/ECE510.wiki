# Welcome to the Nathan Fraly's ECE510 wiki!  

The LLM I will be using for Week 1 is ChatGPT. It is free, powerful, and we have precedent from the Johns Hopkins paper in the efficacy of the model.  

## Week 1 CodeFest, Challenge #4  

This challenge is to recreate the work of the Johns Hopkins paper, generating a LIF based network through co-design. Because only their original prompts were provided, tuning-prompts will be catered to recreate the results in functionality. 

### [Attempt 1](https://github.com/nfraly/ECE510/blob/main/Challenge4Code/lif_neuron_transcript_complete_verbatim.txt) and [results](https://github.com/nfraly/ECE510/tree/main/Challenge4Code):

There were some minor syntax issues, but nothing major. The original paper mistakenly asked for verilog, expecting pre-2005 verilog standard syntax. With this in mind, some of the syntax issues they noticed were not true syntax issues, as SystemVerilog subsumed Verilog in the 2005 standard. Such syntax errors will not be corrected in my attempts. I did notice, however, that variable renaming is not as simple for ChatGPT as I expected. Due to screen size and time constraints, there were some variables/nets that were renamed and some that weren't on certain prompts, forcing me to start from scratch or manually intervene in the coding process. I chose to restart from scratch after the CodeFest time was up, instead prompting chatGPT to continue down the process to get a better idea of what prompts produced better results.

### Attempt 2:
Will do this if time allows, more fun things to work on. Learnings on prompts will be used going forward. 

## Week 2, Challenges 6 and 7

This challenge is to implement a perceptron with two inputs and a sigmoid activation function, then use the learning rule to become NAND and XOR logic functions. I started by co-designing a simple neuron with 2 inputs using a sigmoid activation function, found [here](https://github.com/nfraly/ECE510/blob/main/Challenge6/neuron_trainable_all_gates_csv_weights.c). Using ChatGPT as a vibe-coding partner (the second "person" in the "we" for the rest of this challenge), the perceptron was implemented in C. After the first pass, we began adding helper functions and input arguments for weights and which gate to train the perceptron on. I then had to explicitly tell ChatGPT to add default values for the inputs for ease of use. I noticed there was no checking for bad input data, so we added that next to make the simple perceptron as robust as possible. Once this was complete, we added training through MSE. After asking for training, I asked chatGPT for an explanation which it gave. We added in all basic logic gates as input options, created a make file, then moved on to the animation portion for challenge 7.

In challenge 7, we began work on animating the training. After a few prompts that didn't help much (because I didn't understand the problem!), we began working on the correct animation, which was the truth line animated over the epochs. We had some issues with the gnuplot script, but we ultimately were able to get everything done after a lot of troubleshooting. During the troubleshooting processed, I learned that I typically get worse results if I treat chatGPT like a partner in these scenarios; if I did a little bit of digging into the issue, and reported my findings to chatGPT, it would end up making changes that didn't fix the issue as quickly. However, if I simply show chatGPT the errors (through screenshots or copy/paste), it took less iterations to fix the issue. In both cases, however, it was a very slow process. In the future, I will split the challenges into different conversations in an attempt to alleviate this; it is a common thought that long, multi-topic conversations are difficult for LLMs to follow at times. The animations, script, and makefile to run the script can be found [here](https://github.com/nfraly/ECE510/tree/main/Challenge7).

The transcript for these challenges can be found at [this link](https://chatgpt.com/share/67f96652-a644-8005-8a84-0e78a46d160a).

## Challenge #10 and #11

This week, the challenges are centered around benchmarking to find bottlenecks and then designing solutions for the largest of those bottlenecks. I started by asking chatGPT to identify the bottlenecks based on the code. It identified multiple problems which can be found in the transcript (at the end of this section), and when asked to pick the worst one, it said the epsilon greedy action selector was the biggest bottleneck. All of it's selections made sense, however; identifying things such as the training loop needing multiple lookups, the Q-value updates, and no early termination check. One suggestion was odd though; it pointed out the reward plotting method, but in its own explanation, it said it wasn't a bottleneck. 

I then asked it for a hardware implementation for the action selection, and described a memory for the Q-table, an comparator for the proposed action versus RNG, a max-q selector, and a random action generator (module 4, since there are only 4 directions to go). I asked it for systemVerilog for this hardware implementation, and based on my relatively-knowledgeable experience with SV, it looks sufficient. Due to interest in #11, I did not generate a testbench for this, and instead wanted to see how the GPU-optimized code would benchmark.

Having chatGPT implement a GPU-optimal version of the code was actually only a single prompt, with some fine-tuning of what the benchmark output looked like. After running the code, I was surprised to find that the GPU benchmarking wasn't outputting at all, even though there were pop-up runtime graphs. I decided to get rid of the graphs and simply output it to the same text file that the rest of the benchmark results were going to.

The benchmarking scripts, systemVerilog, and benchmarking results can be found [here](https://github.com/nfraly/ECE510/tree/main/Challenge10). The transcript for the vibe-coding session can be found [here](https://chatgpt.com/share/6826d46e-00c4-8005-9ff4-fb0c221101a4).