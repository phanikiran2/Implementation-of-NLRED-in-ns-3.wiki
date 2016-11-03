#   This is a wiki for Assignment #GP1 in CS822
##  Weekly Progress
### Week 1 (September 15 - 21, 2016)
- Completed setting up a github repository for this project.
- Installed Mercurial and Git on our systems.
- Pushed ns-3.25 on git repository.

### Week 2 (September 22 - 28, 2016)
- Studied how to compile and run programs on ns-3.
- Started reading paper on NLRED.

### Week 3 (September 29 - October 5, 2016)
- Submitted the pseudocode to course instructor.
- Modified the header file and cc file.

### Week 4 (October 6 - 12, 2016)
- Created red-vs-nlred example file.
- Made changes according to the specifications given by the instructor.

### Week 5 (October 13 - 19, 2016)
- Build completes successfully after making the modifications.
- Modified red.rst file.

### Week 6 (October 20 - 26, 2016)
- Added the test case with NLRED enabled in red-queue-disc-test-suite.cc.
- Found bugs in the test case.

### Week 7 (October 27 - November 3, 2016)
- Rectified the bugs found in the test case.
- Ran test.py and verified that NLRED does not affect the existing ns-3 code.
- Successfully completed our project.

##  Summary
- Successfully completed the implementation of NLRED in ns-3.

### List of files modified:-
- `src/traffic-control/model/red-queue-disc.cc`
- `src/traffic-control/model/red-queue-disc.h`
- `src/traffic-control/examples/wscript`
- `src/traffic-control/doc/red.rst`
- `src/traffic-control/test/red-queue-disc-test-suite.cc`

### List of files newly added:-
- `src/traffic-control/examples/red-vs-nlred.cc`