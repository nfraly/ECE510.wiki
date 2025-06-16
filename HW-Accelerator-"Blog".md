# Selecting a project

When beginning to select a project for ECE510, the prospects initially were a bit overwhelming. Selecting a single workload out of the myriad of options seemed difficult, so I started to think about accelerators for things I was actively working on. Initially settling on accelerating NextPNR for open-source synthesis, I began to dig into how the place process worked specifically. 

## Simulated Annealing ([ChatGPT chat here](https://chatgpt.com/share/684f82b8-eb94-8005-9a7e-5546a3bf50a2))

Place and route begins by placing the synthesized cells randomly in the FPGA fabric, and begins to iterate based on the total trace length and timing as it goes. This iteration is done through simulated annealing, where a certain starting "temperature" is decreased as iterations go on, until a target score is achieved or the temperature is too low. Initially, this very iterative process seemed like a great place to start for my project, as doing so many iterations on a CPU seemed wasteful. After digging into the Heilmeir questions, found [here](https://www.darpa.mil/about/heilmeier-catechism), I realized that not only would an accelerator be a poor candidate for optimizing place and route, but also that the only way to add AI into this workload would be to create and train a neural network to create a better "random" starting point. Because of this, the idea was scrapped. This left me roughly 3 weeks behind the suggested pace of the class, with no algorithm to accelerate, let alone an idea of my accelerator's implementation.

## Computer Vision Profiling ([Vibe-Coding session here](https://chatgpt.com/share/684f83ac-11b8-8005-a567-62cdf5877fbf))

Inspired by some of the work a few of my peers had done, I began to look for computer vision algorithms to work on. Originally, there was an algorithm that was Intel's property I was interested in, but it was already heavily optimized to use CUDA and PyTorch, which felt like setting myself up for failure with the time I had lost pursuing the simulated annealing accelerator. Instead, I found RFDETR, an RF-based object detection algorithm ([here](https://github.com/roboflow/rf-detr) is their github). After some casual conversation with fellow students, I began work on profiling this IAW the week 4 codefest, challenge #9. While I was unsuccessful in creating any fancy graphs due to a lack of support for the AMD GPU I own, the results can be replicated by running my profiling script found [here](https://github.com/nfraly/ECE510/tree/main/RFAccel/profile). Running the bash script will create a python environment, install necessary dependencies, and run the callstack profiler generated during [this vibe-coding session with ChatGPT](https://chatgpt.com/share/684f83ac-11b8-8005-a567-62cdf5877fbf). The results showed that, as expected, the add matrix multiply (another term for MAC) was eating up most of the inference time, depending on the exact system used. Results are below:
![image](https://github.com/user-attachments/assets/faed9ba7-2c89-4062-a3f5-cacbd578eb26)


## Selecting accelerator hardware ([Vibe-Coding session here](https://chatgpt.com/share/684f84b0-ac38-8005-a623-baedf512e355))

It was during this period that the class began discussing many different neural network types. One that piqued my interest was a binary spiking neural network, or BSNN, so I asked chatGPT if it was viable for accelerating RFDETR. Something I didn't catch until about 3 days before the end of the term was that ChatGPT implemented the BSNN using assumptions I didn't realize, and made an error in generating the algorithm (lesson learned, make sure you understand your desired hardware very well before generating verilog with ChatGPT). It assumed that the data and weights were quantized on the way in, and it used an XNOR instead of AND to implement the network. While this changes the correctness of the outputs of my work, it doesn't negatively impact the results; XNOR gates are (generally) slower than AND gates, so I didn't fix this. However, if I were to have continued down to the ASIC/FPGA level completely, this would've been addressed.

### Modeling the accelerator in C ([Vibe-Coding session here](https://chatgpt.com/share/684f84b0-ac38-8005-a623-baedf512e355))

Later in that same vibe-coding session (a poor choice on my part, it should've been a new chat for cleaner documentation), I began working on a simulation of the BSNN in C. While working, I saw that a fully-scaled version of the C model was very close in performance to the addmm calls from the profiler script; this, to me, was very promising. With excessive fault injections and excessive bandwidth caps across the simulated PCIe bus, my average time was within 6ms per call. This, at face-value, is an atrocious performance _loss_, but with aggressive fault injections and a far lower-than-actual bandwidth cap on both DRAM and the PCIe bus, being within an order of magnitude was promising enough for me to continue on. The results for the C model are below:

![image](https://github.com/user-attachments/assets/5a65c386-dc56-4db5-b7b8-d00e29b614a8)

### Creating the basic RTL ([Vibe-Coding session here](https://chatgpt.com/share/684f8b9a-2348-8005-aa9e-3078def96fe3))

Cautiously optimistic about the results from my simulations, I immediately dug into generating the RTL code. Some of the work is in the previous section's vibe-code link, but most of the work is present. We started by building the neuron module, then the layers, then the entire stack. Some of the basic issues (wrong data types, missing semi-colons, etc.) won't be mentioned here, but the overall work flow typically involved a starting point, pointing out and correcting some errors, and then continuing with the next stage of the design flow. After running some basic function checks, then scaling our RTL to match the size of RFDETR, here are the results from ChatGPT's analysis:

![image](https://github.com/user-attachments/assets/18a4c8a0-8cea-4afd-bdeb-cce7ff0b0f95)

While this speedup is not as ambitious as I had hoped, there is definitely some under-performing assumptions. A clock speed of 100MHz is pretty low for modern accelerators, and assumes there is no room for clock boosting on the chip our design would go on. 

### Realistic throughput of the design, and the immovable obstacle ([Vibe-Coding session here](https://chatgpt.com/share/684f93b5-16c4-8005-9143-33141435a08f))

This part of the project is where everything started to fall apart. Due to issues with other projects (my capstone) and military obligations (I was informed I will be deploying and there was a multi-week period of... shellshock, so to speak), I was not doing my best work or time management. You can see this in this vibecoding session, where I fought with ChatGPT for multiple days to try to get a solid throughput measurement of my accelerator. I eventually, regrettably so, said to myself "The issue is with the testbench, I've seen that in previous work, let's just move to synthesis for timing analysis and I can math out the throughput myself." There isn't much else to say here; the testbench didn't accurately catch outputs consistently, resulting in hangs on every attempt. When running without trying to time anything, the testbench from the previous step worked fine. 

### Foolish attempts at synthesis ([Vibe-Coding sessions here](https://chatgpt.com/share/684f9547-55d4-8005-8294-2a45c037d375), and [here](https://chatgpt.com/share/684f9560-c644-8005-8648-f4a51f7aebe7), and [here](https://chatgpt.com/c/6840c167-0154-8005-852f-c2df692d071a))

This process is, to put it lightly, not my best work. Frustrated about an upcoming deployment interrupting my academic plans, a group member of my capstone essentially waiting until 3 weeks left to say he couldn't design our circuit board, and a lack of progress on this project's throughput measurements, I began attempting to synthesize a design that had not yet finished simulation testing. The order of the vibe-coding sessions is important, as I began by trying to synthesize the design with Yosys, an open-source toolchain that can target a few small FPGAs. After getting through issues with 2D arrays, data types, parameter passing, and many other problems, synthesis was "achieved"; the report showed that we used ~150 gates. This **should** have been a signal to forget synthesis and get concrete speedup numbers for the project; however, I was determined to commit to my engineering sins and press forward. For hours, chatGPT and I went back and forth on what was causing the problems (as seen in the first vibe-coding session), before I realized the RTL source code I had was an indecipherable mess and there was no way for me to personally understand what was going on. I began attempting synthesis from the bottom up using unit tests and test benches; we made it was far as the addmm wrapper (where we actually interface with the rest of the software). This work is found in the second link in this section's title. Finally, after back-and-forth with ChatGPT, I retested the BSNN, and after a few issues with the testbench modifications not actually coming through on the file links from ChatGPT, I had to have a "pencils down" moment to begin preparing for graduation. 

### Future work

Future work on this project is to actually take a step back; verify that the SV code found in the hardware section functions correctly, and probably blow up the entirety of the "synthesis" directory in the RFAccel folder. I allowed myself to get frustrated and ignore good engineering practices, which made much of the synthesis work unproductive. However, it is still a good lesson in how to vibe-code; make sure you understand what you're doing, where you're trying to go, and at least most of the steps on the way to the destination. 

# Additional context

The github directory is setup for weekly challenges to be in individual folders, while all work directly related to the accelerator is in the folder "RFAccel". The RFAccel directory is split into 4 subdirectories, each appropriately named; one for profiling, modeling, the original hardware description, and synthesis attempts. The synthesis attempts have both an unscaled and scaled version, though neither are high quality work by my own standards. However, given the many external obstacles I faced (an undergrad student, prepping for graduation, finishing capstone, preparing for a military deployment, and desparately looking for a summer internship) throughout this class, I am proud of the work I put forward up to that point. Add in that I spent weeks learning about how FPGA synthesis and Place And Route work while pursuing a deadend, I believe my body of work, while not resulting in a successful product, is a strong foundation for future work. 

# Heilmeir Questions (Moved to the end because I added other prefaces to the end that didn't flow well with the overall blog, so this gets stuck as an appendix as well)
## What are you trying to do? Articulate your objectives using absolutely no jargon.  
      I want to develop hardware that will be able to make object detection faster than existing software based system.
## How is it done today, and what are the limits of current practice?  
      It is currently done mostly on servers or general use processors, which has large data transfer times (in server applications) or is forced to be sequential (general use processor applications). 
## What is new in your approach and why do you think it will be successful?  
      I plan on using the PCIe bus on a local system to transfer data to specialized hardware that is capable of handling parallelized data faster than a general processor. 
## Who cares? If you are successful, what difference will it make?  
      Object detection is used in many applications, such as photoshop, self-driving systems, and many more. By accelerating the inference process, I hope to make the process more convenient for end-users.
## What are the risks?  
      Risk #1 is always that it doesn’t work, or that the time to send the data to the accelerator eclipses the gain of acceleration. Risk #2 is that the accelerator becomes prohibitively expensive or large in order to overcome factors contributing to Risk #1. 
## How much will it cost?  
      The subscription cost of chatGPT should be the only cost of designing the hardware. If I am able to pursue fabrication, more cost assessment will be necessary. 
## How long will it take?  
      It should take the rest of the term to have a design that proves the fidelity of the accelerator, with more time needed if fabrication is pursued. 
## What are the mid-term and final “exams” to check for success?  
      By the end of week 8, I’d like to prove that the hardware model is faster than the software benchmarking, and by the end of week 10 I’d like to prove that the time gain is larger than time lost from data transfer. 
