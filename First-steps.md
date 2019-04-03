The class eegdata is the basic class for (S)EEG data pre-processing and analysis. It contains several attributes and methods to import EEG recordings from different file formats (.txt, .mat, .edf, .hdf5)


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

The object eeg contains several attributes that can be explored using the following command:

```
x.__dict__
```

In particular, the recordings are stored in ```x.data``` as a numpy array. Each row corresponds to a signle channel. Other attribues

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


## Visualizing and pre-processing (S)EEG recordings

The class `eegdata` contains methods to filter 

`x.notch_filter()` will apply a notch filter at 50 Hz and its multiples.


### Other methods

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
ps(channels=[0,34])
```

will plot the power spectrum of channels 0 and 34. If no channels are specified all channels will be displayed.




## Spectrogram and total power in the f-bands of interest

To compute the spectrogram of channel 54 from 5 to 7Hz use the function

```
pw=spectrogram(x,ch=54,startf=5,endf=7)
```

The function will return a myarray object. Myarray is a numpy array that inherits meta-data contained in x.

When not specified, the default values of startf and endf are 1 Hz and `x.sampling/2-x.sampling/5` Hz, respectively.

Use `tfplot2` to plot the spectrogram:

```
tfplot2(10*np.log(pw),clabel='Power (dB)')
```

For the computation of the spectrogram, the function automatically subdivides the interval (startf,endf) into narrow bands (s,s*0.1*s) until endf is surpassed. The lower bounds and upper bounds of these narrow bands are stored in pw.lbounds and pw.ubounds, respectively.
For the example below:

```
>>> pw.lbounds
[3.0,
 3.3,
 3.63,
 3.993,
 4.3923,
 4.83153,
 5.314683,
 5.8461513,
 6.43076643]
>>> pw.ubounds
[3.3,
 3.63,
 3.993,
 4.3923,
 4.83153,
 5.314683,
 5.8461513,
 6.43076643,
 7.073843073000001]
 ```

The shape of pw will be (number of narrow bands,samples). For example, `pw[3,:]` will return an array with the power values in the 3rd band, i.e., in (3.993,3.63) Hz.

Summation over the first axis will return the total power carried between 3 and 7.07 Hz:

```
pw_s=pw.sum(axis=0)
```