The class eegdata is the basic class for (S)EEG data pre-processing and analysis. It contains several attributes and methods to import EEG recordings from different file formats (.txt, .mat, .edf, .hdf5). In this section, we briefly described how to use this class. The commands shown here correspond to the first example of the script `tutorial.py`.


## Importing (S)EEG recordings

First create an instance of the class eegdata:

```
import epylab as epy
x=epy.eegdata()
```

Read simulated SEEG recordings in HDF format from the folder 'data':

```
filename='P0sz0_example20signals.hdf5'
eeg.loadHDF5('data/'+filename)
```

The object ```eeg``` contains several attributes that can be explored using the following command:

```
x.__dict__
```

In particular, the recordings are stored in ```x.data``` as a numpy array. Each row of the matrix contains the time series of one recording site.

Other attribues:

```
pw.channels      # number of channels
pw.samples       # number of time points
pw.sampling      # sampling rate
pw.span          # time span of the whole recording in seconds
pw.subject       # subject id
pw.seizure       # seizure id
pw.filename      # filename
pw.channellabels # channel labels
```


## Visualization and pre-processing

The class `eegdata` contains methods to visualize and pre-process the data.

### Filters

The command `x.notch_filter()` applies a notch filter at 50 Hz and its multiples to remove the effect of the alternate current. Additionaly, the data can be bandpass filtered in the frequency range `[low,high]` using the following command: `x.bandpass(lowpass,highpass)`.

The command

    def cut(self, channels=None, startt=None, endt=None):
    def downsample(self,newsampling):



### Vizualization

    def ps(self,channels=None):



```
channels=[0,2,4,5]
x.plot(channels)
```

will produce a plot showing the signals recorded by channels 0, 2, 4, 5.

If no channels are specified in ```x.plot()``` all channels will be displayed. The user can specifiy the period of interest:

```
x.plot(channels,startt=3,endt=15)
```

The resulting plot will show the signals from the selected channels between t=3 s and t= 15 s.

```
eeg.ps(channels=[0,34])
```

will plot the power spectrum of channels 0 and 34. If no channels are specified all channels will be displayed.




