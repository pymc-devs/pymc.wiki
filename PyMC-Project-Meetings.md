Held on the 1st Friday of each month, 10Eastern/15GMT/16Europe @ [http://appear.in/pymc](http://appear.in/pymc)

# Meeting 2017-05-05

## Agenda

1. Documentation
   1. Docathon
   2. Documentation leader: Austin Rochford
   3. Separate documentation/book repository
      1. Separate API vs. math/stats documentation
2. API changes
   1. New VI interface
   2. Spec out Results object functionality
3. GPU support
4. Removal of sqlite and text backend (Xray)
   1. develop a serialization API
   2. explore xray as solution
5. Better defaults for sample() (draws=1000, tune=500, njobs=4)
6. Adrian proposal: New results object returned by sample() that contains trace, but also Rhats, ELBOs, convergence report
7. Release of 3.1
   1. Review release checklist
   2. Deprecation warnings
8. Outreach and educationm
   1. Conference talks
   2. Tutorials
   3. Short courses — share materials?
9. Google Summer of Code
   1. Maxim: Taku, Thomas
   2. Bill Engels: Chris, Austin
   3. Bhargav Srinivasa: John, Colin

## Notes

- Can we ask NumFOCUS to help funded expanded TravisCI testing?
- We need a review of our testing runs
    - can some tests be dropped or run more infrequently?
- Separate PP education from PyMC functionality
- Need a simple common return object/structure across all inference methods
    - dict?
    - create a spec for return object
- float32 throughout PyMC3 coming in GSoC
- size/shape handling could use refactoring
- Place to aggregate resources and tutorials
- PyMC3 course at Harvard: [Check it out!](http://iacs-courses.seas.harvard.edu/courses/am207/)

