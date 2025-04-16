This week's challenges are about the FrozenLake Q-Learning algorithm, and how LLMs can assist in identifying and potentially correcting bottlenecks. The first challenge, challenge #10, is to identify and accelerate computational bottlenecks in the code as-is. Challenge #11 is to optimize the code for a GPU, and benchmark the optimized and original versions to see how much (if any) speedup there is. 

# Challenge 10, HW acceleration

I started by asking chatGPT to identify bottlenecks. It identified three possible issues and some solutions:  

    Updating both self.q and self.new_q after each episode: solved by copying only modified entries, or doing an in-place update.

    The State class is instantiated repeatedly: solved by updating internal state (this is done to reset the state in a lazy way, I believe)

    No early termination or convergence checking: Did not offer a solution for this. 

