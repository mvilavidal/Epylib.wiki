## The spectrogram

The function `epy.spectrogram(eeg, ch=C, startf=f1, endf=f2)` computes the spectrogram of the channels specified in the list `C` using the Hilbert transform method. Each channel's signal is first filtered in narrow-band frequency windows spanning the frequency range `[f1,f2]`. For each narrow band, the envelope is extracted using the Hilbert transform. Finally, the envelopes are squared to obtain instantaneous power time courses for each channel and narrow-band frequency window. If no channel is specified, spectrograms for all channels' signals are computed at once. Note that in some cases this might represent a high memory load and it might be better to do the computations sequentially. If no enpoints are specified for the frequency range, these are taken to be 1 and 3/10 of the sampling frequency, respectively.

As an example, to compute the spectrogram of channel 1 from 5 to 7 Hz use the function

```
pw=epy.spectrogram(eeg,ch=54,startf=5,endf=7)
```

The function will return a MetaArray object.

### The class MetaArray

MetaArray is a numpy array that inherits meta-data contained in x.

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

## The TC-plot

![TCplot](https://raw.githubusercontent.com/mvilavidal/Epylib/master/images/tcplot.png)