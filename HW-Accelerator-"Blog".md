# Selecting a project

When beginning to select a project for ECE510, the prospects initially were a bit overwhelming. Selecting a single workload out of the myriad of options seemed difficult, so I started to think about accelerators for things I was actively working on. Initially settling on accelerating NextPNR for open-source synthesis, I began to dig into how the place process worked specifically. 

## Simulated Annealing

Place and route begins by placing the synthesized cells randomly in the FPGA fabric, and begins to iterate based on the total trace length and timing as it goes. This iteration is done through simulated annealing, where a certain starting "temperature" is decreased as iterations go on, until a target score is achieved or the temperature is too low. Initially, this very iterative process seemed like a great place to start for my project, as doing so many iterations on a CPU seemed wasteful. After digging into the Heilmeir questions, found [here](https://www.darpa.mil/about/heilmeier-catechism), I realized that not only would an accelerator be a poor candidate for optimizing place and route, but also that the only way to add AI into this workload would be to create and train a neural network to create a better "random" starting point. Because of this, the idea was scrapped. This left me roughly 3 weeks behind the suggested pace of the class, with no algorithm to accelerate, let alone an idea of my accelerator's implementation.

## Computer Vision

Inspired by some of the work a few of my peers had done, I began to look for computer vision algorithms to work on. Originally, there was an algorithm that was Intel's property I was interested in, but it was already heavily optimized to use CUDA and PyTorch, which felt like setting myself up for failure with the time I had lost pursuing the simulated annealing accelerator. Instead, I found RFDETR, an RF-based object detection algorithm ([here](https://github.com/roboflow/rf-detr) is their github). 