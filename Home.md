# This is wiki for Assignment #GP2 in CS822

## Weekly progress

### Week 1 (September 15 - 21, 2016)

- Completed setting up a github repository for this project.
- Consulted the course instructor to get advise to start the project.
- Successfully installed ns-3-dev on Ubuntu 16.04.
- Synchronized the local repository with remote github repository.

### Week 2 (September 22 - 28, 2016)

- Studied how to compile and run programs on ns-3.
- Studied the working of MADPIE algorithm.

### Week 3 (September 29 - October 05, 2016)

- Submitted the pseudo-code to course instructor.
- Modified the header file.
- Modified the cc file.
- Build completes successfully after making the modifications.

### Week 4 (October 06 - 12, 2016)

- Modified PIE example to support MADPIE. 
- Submitted the MADPIE parameter list to course instructor.

### Week 5 (October 13 - 19, 2016)

- By experimentation found that the output of MADPIE remains same for HardDelay value from 0ms to 107ms.
- By experimentation found that the performance of MADPIE can be improved when the value of epsilon in average  departure rate calculation is changed from 0.5 to 0.2.
- Checked the performance of MADPIE for UDP traffic and found that the results are not that good as for TCP traffic.

### Week 6 (October 20 - 26, 2016)

- Created Test cases for MADPIE for the following scenarios
   - mix TCP & UDP
   - light TCP
   - heavy TCP
   - bursty UDP (max burst = 0 ms)
   - bursty UDP (max burst = 100 ms)
- Updated the pie.rst file.
- Added CheckQueueDelay function in example for plotting queue-delay graphs.
- Tried to add test case for MADPIE in pie-testcase-suite but the output we get is wrong.

### Week 7 (October 27 - 31, 2016)

- Test case for MADPIE added successfully.
- Developed the following examples and sent the plots for verification to Course Instructor.
   - Queue delay and throughput for light TCP
   - Queue delay and throughput for heavy TCP
   - Queue delay and throughput with mix TCP & UDP
   - Burst control with short lived UDP traffic
- Successfully completed our project.

## Summary

Successfully completed the implementation of MADPIE in ns-3.

### List of files modified:

- `src/traffic-control/model/pie-queue-disc.cc`
- `src/traffic-control/model/pie-queue-disc.h`
- `src/traffic-control/examples/wscript`
- `src/traffic-control/examples/pie-example.cc`
- `src/traffic-control/doc/pie.rst`
- `src/test/ns3tc/pie-queue-disc-test-suite.cc`
