This week's challenges are about the FrozenLake Q-Learning algorithm, and how LLMs can assist in identifying and potentially correcting bottlenecks. The first challenge, challenge #10, is to identify and accelerate computational bottlenecks in the code as-is. Challenge #11 is to optimize the code for a GPU, and benchmark the optimized and original versions to see how much (if any) speedup there is. 

# Challenge 10, HW acceleration (transcript here)

I started by asking chatGPT to identify bottlenecks. It identified three possible issues and some solutions;

---Updating both self.q and self.new_q after each episode, solved by copying only modified entries, or doing an in-place update.

---The State class is instantiated repeatedly, solved by updating internal state (this is done to reset the state in a lazy way, I believe)

---No early termination or convergence checking, Did not offer a solution for this. 

These all make decent sense. It didn't discuss the bottle neck at the actual calculation of the new q_value, which was something we talked about in class, but this is likely due to the LLM looking at the algorithm and seeing where it causes bottle necks, as opposed to looking at it as where the most cycles are burned each iteration. 

When asked, it says the biggest bottleneck is the epsilon-greedy policy in the Action() method. The proposed hardware solution essentially stores the Q-table in on-chip memory, determines if a random or q-value action will be taken, then either selections the best q-value or randomly generates an action option depending on the action type. It offers an optional extension to add a MAC unit for the q-value update, but we dug into this in class so I'm not interested.

When prompted to provide the SystemVerilog code, it did not give me the memory implementation for the Q-table, instead treating it as an external module. While it did ask me if I wanted an implementation with the memory attached, it would have been nice to have it give me the exact implementation it described. However, memory isn't particularly interesting in SystemVerilog, so I won't worry about it. The RTL source code is easy to read, well-commented (if a bit over-commented, perhaps). It can be found here (INSERT_LINK_LATER). 

# Challenge 11, optimizing Frozen Lake for GPU

I started by simply asking ChatGPT to optimize the code for GPU use. It suggested rewriting the code as PyTorch and setting it up to run parallel episodes on the GPU, in addition to suggesting vectorizing. I then had it add in benchmarking for both the CPU and GPU versions. After running the benchmarks, the CPU version is the fastest, though the batched-GPU version is not far behind! The single-episode version of the GPU is the worst. Results can be found here (INSERT LINK LATER). This matches what we discussed in class, where the optimized version can run slower than the CPU version due to bus latency and other overhead.