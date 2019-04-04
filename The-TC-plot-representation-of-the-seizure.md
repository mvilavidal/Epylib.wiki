## The spectrogram

The function `epy.spectrogram(eeg, ch=C, startf=f1, endf=f2)` computes the spectrogram of the channels specified in the list `C` using the Hilbert transform method. Each channel's signal is first filtered in narrow-band frequency windows spanning the frequency range `[f1,f2]`. For each narrow band, the envelope is extracted using the Hilbert transform. Finally, the envelopes are squared to obtain instantaneous power time courses for each channel and narrow-band frequency window. If no channel is specified, spectrograms for all channels' signals are computed at once. Note that in some cases this might represent a high memory load and it might be better to do the computations sequentially. If no enpoints are specified for the frequency range, these are taken to be 1 and 3/10 of the sampling frequency, respectively.

As an example, to compute the spectrogram of channel 10 from 1 to 150 Hz use the function

```
pw=epy.spectrogram(eeg,ch=10,startf=1,endf=150)
```

This function will return a MetaArray object, a numpy array that inherits meta-data contained in `eeg`. For the computation of the spectrogram, the function automatically subdivides the interval `[startf,endf]` into narrow-band frequency windows of proportional width `[f0,f0*r]` until `endf` is reached. The parameter `r` is set to 0.1 by deafault and can be changed by passing the optional argument 'bandwidth' to the function `epy.spectrogram()`. The bandstep can also be controlled using the argument 'bandstep'. Refer to the function Docstrings to see how to use the different parameters.

The lower bounds and upper bounds of each narrow band are stored in `pw.lbounds` and `pw.ubounds`, respectively. If a channel is specified, 'pw' has shape (Nf,eeg.samples), where Nf is the number of narrow-band frequency windows. If no channel is specified, 'pw' has shape (eeg.channels,Nf,eeg.samples). As an example, if the i-th narrow band ranges from 45 to 50 Hz, `pw[:,i,:] will return a matrix, wherein each row contains each channels' instantaneous power values in the specified frequency band.

The function `epy.tfplot()` can be used to visualize the spectrogram of channel 'ch':

```
epy.tfplot(10*np.log(pw[ch,:,:]),clabel='Power (dB)')
```


![Hilbert spectrogram](https://raw.githubusercontent.com/mvilavidal/Epylib/master/images/spectrogram.png)


## The TC-plot representation of the seizure


Summation of all power values in 'pw' over the frequency axis (axis=1) will return the total power carried between 1 and 150 Hz:

```
pwBroad=pw.sum(axis=1)
```

Note that particularizing this summation over specific indices results in band-limited power.

The resulting matrix can be visualized using the so-called **TC-plot**, a 2-D (**T**ime vs **C**hannel) representation of the seizure that summarizes the time course of all power values using a color code: `epy.tcplot(pwBroad,usechlabels=True)`.

In the second example of `tutorial.py` we analyze real power time courses during ictal epochs. The dataset and a detailed description can be found in OSF (https://osf.io/nmxfy/). Each file contains the instantaneous power time courses at different recording sites during an ictal event. Recordings comprise the ictal epoch along with 60 seconds of pre- and post-ictal activity shown for comparison. Each seizure is represented in 5 different frequency bands.

Here we show the TC-plot representation of the first seizure using the broadband power:

![TCplot](https://raw.githubusercontent.com/mvilavidal/Epylib/master/images/tcplot.png)

A key aspect of the TC-plot is that power values are shown as z-scores with respect to the distribution obtained by pooling all channels' power values during the first 40 seconds of pre-ictal basal state. This provides an easy interpretation of color intensity in terms of power changes with respect to the pre-ictal activity.