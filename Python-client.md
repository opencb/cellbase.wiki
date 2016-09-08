# PyCellBase

- This Python package makes use of the exhaustive RESTful Web service API that has been implemented for the [CellBase] database.
- It enables to query and obtain a wealth of biological information from a single database, saving a lot of time.
- As all information is integrated, queries about different biological topics can be easily and all this information can be linked together.
- Currently *Homo sapiens*, *Mus musculus* and a total of 48 species are available and many others will be included soon.
- More info about this package in the [Python client tutorial] of the [CellBase Wiki]

## Package notes

- **PyCellBase** is compatible with both Python 2 and 3.
- It is distributed:
  - With the rest of the CellBase code at `cellbase/clients/python`.
  - Via *PyPI - the Python Package Index* **(not available yet)**

## General usage

**PyCellBase** code can be accessed at `https://github.com/opencb/cellbase/tree/develop/clients/python/pycellbase`.

## Installation
### Cloning

PyCellBase can be cloned in your local machine by executing in your terminal::

```
$ git clone https://github.com/opencb/cellbase.git
```

Once you have downloaded the project you can install the library::

```
$ cd cellbase/clients/python
$ python setup.py install
```
### PyPI

**(not available yet)**

[CellBase]: https://github.com/opencb/cellbase
[CellBase Wiki]: https://github.com/opencb/cellbase/wiki
[Python client tutorial]: https://github.com/opencb/cellbase/wiki/Python-client-library