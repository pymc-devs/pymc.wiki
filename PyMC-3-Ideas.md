## Essential features

- Python 3 compatibility
- Automatic multiprocessing
    - See https://github.com/pymc-devs/pymc/issues/48 for discussion.
- New gradient-based samplers
- multiple chains

## Replace former Fortran backend

- Cython
    - Pro:
        - Few changes to existing infrastructure
        - Can use random functions from GSL (http://www.manpagez.com/info/gsl-ref/gsl-ref-1.12/gsl-ref_310.php#SEC310): fast and well tested. However: GSL is GPL which is incompatible with AFL.
- Theano
    - Pro:
        - Can use automatic differentiation for gradient-based samplers.
        - Can use GPU
        - Full algebraic graph might find more optimizations.

## Wish list

## Notes
With multiprocessing, it may be necessary to specialize on a particular backend, rather than trying to support multiple backends, due to issues in writing from multiple processes to the same database.