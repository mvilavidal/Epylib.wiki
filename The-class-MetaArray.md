`MetaArray` is a subclass of the numpy `ndarray` class with extended metadata functionality.

A MetaArray object has a set of associated attributes that store metadata. For a MetaArray `marray`, `marray.__dict__` returns a dictionary with all attributes. The content of an attribute `k` can be accessed with `marray.k` or `marray.__dict__[k]`.

A 'MetaArray' object can be initialized from an array-like variable (list or numpy array) using:

```
marray=epy.MetaArray(a, **kwargs)
```

Keyword arguments can be used to specify attributes of the object upon initialization.

The package Epylib includes function to read and retrieve arrays with metadata in '.npy'+'.mat' format or in '.hdf5' format. We strongly recommend using the latter:

```
marray=epy.loadHDF5(filename)
epy.saveHDF5(marray, filename)
```








