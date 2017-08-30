Held on the 1st Friday of each month, 10Eastern/15GMT/16Europe @ [http://appear.in/pymc](http://appear.in/pymc)

# Meeting: Friday August 4, 2017 


## Agenda
1. Documentation
  - Schedule next Docathon
  - Reviewers of written docs
      - poll discourse for help (split time between new docs and review)
  - Decided on rst-format for new docs
  - PyMC3 gallery
    - Colin is going to try a thing in ~2wks if no one else does
2. Google Summer of Code updates
  1. Bill
  2. Maxim
    1. Upcoming Grouped VI API https://github.com/pymc-devs/pymc3/pull/2416
    2. Hierarchical VI thoughts https://arxiv.org/abs/1511.02386
3. Initialization defaults
4. Courses and tutorials
  1. DataCamp
  2. NIPS 2018
  3. PyData NY
5. ICML Papers
  1. There are a lot of good papers(https://sites.google.com/view/implicitmodels/accepted-papers):
      1. Gradient Estimators for Implicit Models
      2. Implicit Variational Inference with Kernel Density Ratio Fitting


## Notes

Potential docathon times

- weekends
- Late-august/early september

New users for doc review

reST vs notebooks for documentation
colin will have a look at a gallery
Continuum for benchmarking models

GP

- restructuring of GP codebase
- accomodating several uses for a GP object

VI

- grouped VI for separating different parts of the model with different complexity

Inirialization

- general feeling that ADVI alone is not optimal for initialization
- mass matrix initialization might be the way to go


# Meeting 2017-06-02


## Agenda

1. Ongoing Python 2 support
  - http://www.python3statement.org/
2. GSoC updates
  - Travel grants
  - VI update from Maxime
  - RMHMC update from Bhargav
  - GP update from Bill: https://bwengals.github.io/
3. Setting up of discourse.pymc3.org
  - we can set up the discourse channel now - however we need to decide the name (future proofing basically): discourse.pymc3.com/discourse.pymc.com/discourse.pymc-dev.com
4. 3.1 release
5. Example notebooks and scripts
6. Docathon
  - Splitting API docs and modeling how-tos
    - Open source PyMC3 book? (long term)
  - Add sphinx gallery
7. NumFOCUS Summit


## Notes
- Add ourselves to python3statement
- Add warning to PyMC 3.1
- Commit to sunsetting Py2 support by 2020?
- Discourse to be set up as a sub domain of pymc.io
- Implement immediate feature freeze prior to 3.1 release
  - The major blocker: ensuring notebooks run in current master
  - We will "divide and conquer" to get all the notebooks running as soon as we can 
- There was support for continuing the maintenance of notebooks within the repository. 
  - Recognition that while we would prefer to have notebooks pass unit testing with every commit, this is not realistic
  - Current approach: occasionally sweep through and manually test notebooks, with more deliberate testing prior to release
  - Colin has a nice tool for testing notebooks
- Strong support for docathon.
  - Create doodle poll for a day (maybe a polling tool within Slack?)
  - Create an issue with potential doc targets
      - Create feature branch for docathon output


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

