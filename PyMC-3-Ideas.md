## Essential features

- Python 3 compatibility
- Automatic multiprocessing
    - See https://github.com/pymc-devs/pymc/issues/48 for discussion.
- New gradient-based samplers
- multiple chains

## Wish list

## Notes
With multiprocessing, it may be necessary to specialize on a particular backend, rather than trying to support multiple backends, due to issues in writing from multiple processes to the same database.