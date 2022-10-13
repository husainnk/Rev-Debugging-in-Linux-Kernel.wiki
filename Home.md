CS5204 Operating Systems - Fall 2022

## Project Proposal

**“Reverse Debugging in Linux Kernel”**

## Team Members
* Komal Gupta
* Mohamed Husain Noor Mohamed
* Nidhi Chopdekar
* Nitheesh Prakash
* Nivishree Palvannan
* Sandeep Errabelly
* Uday Kiran Podugu

## INTRODUCTION

Linux kernel failures are usually difficult to debug due to the vast code base and complex control flow. Especially non deterministic bugs such as race conditions in kernel will be hard to reproduce and makes it even more difficult to debug. Our project's objective is to build a practical solution that enables developers to debug and look into the root cause of errors in the Linux kernel. 

People from Microsoft Research have implemented a reverse debugging infrastructure for Windows Kernel [1]. They have used Intel Processor Trace(Intel PT) which gathers per core data on how software is executed, including control flow, execution modes, and timings, and converts it into highly compressed binary packets. Context switch history is also collected as each core can run different threads within a given time period. A decoder is used to decode the compressed data and analyze the context switch history to come up with a control flow graph. We are planning to implement a similar model for reverse debugging the Linux Kernel failures. By capturing control flow before the kernel faults, we can debug non deterministic bugs as we dont need to rerun and reproduce the bug again. 

As a first step we will generate the instruction trace and context switch history. Then we will generate control flow to get per thread instruction flow. We are planning to debug any race condition in Linux Kernel with the generated control flow. By logging all the instructions we will get more fine grain details than other tracing tools like ftrace or dtrace. So we expect to identify the root cause of bugs which are challenging to debug with the other tools.

## PERSONNEL PLAN

Tag Red: Generating trace from Intel PT using perf tool, understanding the control flow and root cause analysis using the generated control flow.
Sandeep Errabelly
Uday Kiran Podugu
Komal Gupta
Mohamed Husain Noor Mohamed


Tag Blue: Generating context switch history, interpreting the trace data, working on benchmarks and comparing with other benchmarking techniques.
Nidhi Chopdekar
Nitheesh Prakash
Nivishree Palvannan

For generating control flow, both traces from intel PT and context switch history need to be combined. So everyone will be working together. Within the sub-groups, we will be splitting the tasks as we progress.

We are planning to have weekly meetings between each subgroup and a bi-weekly meeting with the entire group (lol).


References:
Ge, X. (2020). Reverse Debugging of Kernel Failures in Deployed Systems | USENIX. Retrieved September 7, 2022, from https://www.usenix.org/conference/atc20/presentation/ge