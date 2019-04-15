# The class eegdata: metadata and methods

The class eegdata is the basic class for (S)EEG data pre-processing and analysis. It contains several attributes and methods to import EEG recordings from different file formats (.txt, .mat, .edf, .hdf5). In this section, we briefly described how to use this class. The commands shown here correspond to the first example of the script `tutorial.py`.


## Importing (S)EEG recordings

First create an instance of the class eegdata:

```
import epylib as epy
eeg=epy.eegdata()
```

Read simulated SEEG recordings in HDF format from the folder 'data':

```
filename='P0sz0_example20signals.hdf5'
eeg.loadHDF5('data/'+filename)
```

The object ```eeg``` contains several attributes that can be explored using the following command:

```
eeg.__dict__
```

In particular, the recordings are stored in ```eeg.data``` as a numpy array. Each row of the matrix contains the time series of one recording site.

Other attribues:

```
eeg.channels      # number of channels
eeg.samples       # number of time points
eeg.sampling      # sampling rate
eeg.span          # time span of the whole recording in seconds
eeg.subject       # subject id
eeg.seizure       # seizure id
eeg.filename      # filename
eeg.channellabels # channel labels
```

Execute the following commands to see the number of channels, the sampling rate and the number of time points stored in `eeg`.

```
print eeg.channels,eeg.samples
print eeg.sampling
```



## Visualization and pre-processing

The class `eegdata` contains methods to visualize and pre-process the data.

### Pre-processing

The command `eeg.notch_filter()` applies a notch filter at 50 Hz and its multiples to remove the effect of the alternate current. Additionaly, the data can be bandpass filtered in the frequency range `[low,high]` using the following command: `eeg.bandpass(lowpass,highpass)`. After filtering a new attribute `eeg.filter` will sequentially store the information of the applied filters.

The sampling frequency is stored in `eeg.sampling`. In some cases, it might be useful to perform a downsampling before proceeding with the analysis or visualization. The recordings can be resampled at a sampling frequency `samplingNEW` with: `eeg.downsample(samplingNEW)`.

Finally, imagine that you have a recording from 20 channels with a total time span of 30 s. And say that you want to extract a chunk from 3 to 17 seconds for channels 0,1,2,15. This can be done with:

```
t1=3
t2=17
C=[0,1,2,15]
eeg2=eeg.cut(channels=C, startt=t1, endt=t2)
```


### Vizualization

The class `eegdata` incorporates a method to facilitate the visualization of the (S)EEG recordings. The command

```
C=[0,1,2,11,13]
eeg.plot(channels=C)
```

produces a plot showing the signals recorded by the channels in C. If no channels are specified all signals will be displayed. Additionally, a subperiod of interest can be specified with the arguments `startt` and `endt` (in seconds):

```
eeg.plot(channels,startt=10,endt=13)
```

If channel labels are automatically stored in `eeg.channellabels` or are manually introduced by the user, the optional argument `usechlabels` can be set to `True` to have those labels appear in the plot instead of the array indices:

```
eeg.plot(channels,startt=10,endt=13,usechlabels=True)
```

![Raw signals](https://raw.githubusercontent.com/mvilavidal/Epylib/master/images/eeg_plot.png)


Finally,

```
eeg.ps(channels=[1,2])
```

will plot the power spectrum of channels 1 and 2:

![Power spectrum](https://raw.githubusercontent.com/mvilavidal/Epylib/master/images/eeg_ps.png)

If no channels are specified all channels will be displayed.



# The class MetaArray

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


