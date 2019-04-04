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

## The TC-plot

![TCplot](https://raw.githubusercontent.com/mvilavidal/Epylib/master/images/tcplot.png)