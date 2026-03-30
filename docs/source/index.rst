.. PyDataStructs documentation master file

Welcome to PyDataStructs's documentation!
=========================================

PyDataStructs is a Python package designed to provide a wide range of data structures and algorithms used in computer science. The project also focuses on implementing efficient algorithms, including parallel implementations.

To the best of our knowledge, a comprehensive and well-designed library covering most data structures and algorithms in a single package is still evolving, and this project aims to fill that gap.

In future releases, once the software design becomes more stable, we plan to provide APIs for additional languages such as C++ and Java.

.. note::
   This project is under active development, and contributions are welcome.

Installation
============

After changing your directory to the project root, install the package using:

.. code-block:: bash

   python scripts/build/install.py

For development purposes:

.. code-block:: bash

   python scripts/build/develop.py

Building Documentation
----------------------

To build the documentation locally:

.. code-block:: bash

   pip install -r docs/requirements.txt
   sphinx-build -b html docs/source/ docs/build/html

Ensure that your Python version is 3.8 or higher.

Why PyDataStructs?
==================

1. **Unified Package**  
   A single package that provides multiple data structures and algorithms.

2. **Consistent and Clean Interface**  
   APIs are designed to be consistent, intuitive, and easy to use.

3. **Well Tested**  
   The codebase is thoroughly tested, with high test coverage to ensure reliability.

Why do we use Python?
=====================

Although Python is slower than compiled languages like C++, it enables rapid development and easier experimentation with software design and APIs.

Once the design stabilizes, the implementation can be translated to a C++ backend for improved performance while maintaining Python usability.

Contents
========

.. toctree::
   :maxdepth: 1

   tutorials.rst
   pydatastructs_sphinx_graphs
   contributing.rst
   authors.rst
   pydatastructs/pydatastructs.rst
