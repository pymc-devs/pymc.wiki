* Improve support for Variational Inference.
* Speed optimizations.
* Make sampling methods pure theano.
* Get rid of recursive calls, especially in NUTS (I look at them with suspicion when there are issues about memory)
* Some way to monitor for performance regressions (wes mckinney worked on something like this once). This one would probably be an independent project.