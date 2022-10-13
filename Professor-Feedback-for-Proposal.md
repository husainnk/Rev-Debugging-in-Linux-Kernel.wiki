
Feedback in class:
→ Select a simple error to debug

→ Stick to single process / core



Canvas Feedback:
- This project sounds very ambitious and the proposal needs to be a bit more detailed for me to really understand what you are going to be building and measuring.
    
    ***Building: Reverse debuging infra - Reading Intel-PT using perf, context switch analysis. control flow generation.***
    
    Measuring: Debugging difficulty, overhead
    
- How will you know that your system
works? Will you introduce a synthetic race condition and find it
through your determined instruction flows?
    
    ***Yes, recreate any rold kernel race conditions.***
    
- Can you reuse any analysis tools from REPT/Kernel REPT?
    
    ***No, currently Kernel REPT is available only for Windows kernel.***
    
- Do you require kernel modifications? Do you need to run the measurements on a bare-metal machine?
    
    ***Not sure, but to access Intel-PT we might need to modify.***
    
- Are there assumptions you can make to simplify the problem? Would it make sense to limit the number of cores?
    
    ***We might need to use only 2 cores to make the analysis part easier.***
    
- How do you intend to compare the debugging difficulty with other techniques? Are there particular metrics you have in mind?
    
    First thing is that we believe with other tools like ftrace we cannot find the root cause of any non-deterministic bugs. 
    
- Will you measure overhead or other metrics?
    
    Yes, we will be measuring the overhead.