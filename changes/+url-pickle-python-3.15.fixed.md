`join()` and `unauth()` return a `URL` that pickles on Python 3.15, which refuses a `ParseResult` that is instantiated directly (https://github.com/python/cpython/issues/160761).
