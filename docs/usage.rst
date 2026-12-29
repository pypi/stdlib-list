Usage
=====

Getting The List of Libraries
-----------------------------

``stdlib_list.stdlib_list`` returns the list of libraries in stdlib for any given version (by default, current python version).

In particular:

::

    In [1]: from stdlib_list import stdlib_list

    In [2]: libs = stdlib_list("3.4")

    In [3]: libs[:6]
    Out[3]: ['__future__', '__main__', '_dummy_thread', '_thread', 'abc', 'aifc']


Filtering the List
------------------

Use ``top_level_only=True`` to get each top-level name once. For example,
``email.message`` and ``email.mime.text`` both contribute the name ``email``.
Use ``exclude_test_package=True`` to omit ``test`` and its submodules while
keeping ``unittest``. You can combine both options::

    >>> from stdlib_list import stdlib_list
    >>> libs = stdlib_list("3.8", top_level_only=True, exclude_test_package=True)
    >>> "email" in libs and "email.message" not in libs
    True
    >>> "test" in libs
    False


Checking if a Module is part of stdlib
--------------------------------------

``stdlib_list.in_stdlib`` provides an efficient way to check if a module name is part of stdlib.
It relies on ``@lru_cache`` to cache the stdlib list and query results for similar calls. Therefore it is much more efficient than ``module_name in stdlib_list()`` especially if you wish to perform multiple checks.

In particular:

::

    >>> from stdlib_list import in_stdlib
    >>> in_stdlib('zipimport')  # built in
    True
    >>> in_stdlib('math')       # C-API stdlib module, but linked as extension (on my machine)
    True
    >>> in_stdlib('numpy')      # C-API extension, not stdlib
    False
    >>> in_stdlib('sys')        # built-in (and special)
    True
    >>> in_stdlib('os')         # Python code in stdlib
    True
    >>> in_stdlib('requests')   # Python code, not stdlib
    False


.. automodule:: stdlib_list
    :members: stdlib_list, in_stdlib
