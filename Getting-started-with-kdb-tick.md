## Download and run q/kdb+

Visit http://kx.com/software-download.php and download q for your operating system. Unzip the archive. Depending on your operating system you find a folder called:

* Linux: l32
* Windows: w32
* Mac OSX: m32

Inside this folder is the q binary. To start a q process on Mac OS X:
```
QHOME=/path/to/your/extracted/archive m32/q
```

Replace m32 with the version that fits your OS.

## Download and run kdb+tick

You can download kdb+tick here: http://code.kx.com/wsvn/code/kx/kdb%2Btick/
You need the tick.q file and the tick folder. Put all this stuff in the folder where your extracted archive lives from above.

Now you need a schema e.g. http://code.kx.com/wsvn/code/kx/kdb%2B/tick/sym.q
put the sym.q file in the tick folder.

It should now look like this:
```
[...]/tick.q
[...]/tick/r.q
[...]/tick/u.q
[...]/tick/sym.q
```
Than start q process:
```
q tick.q sym ./data/ -p 5010
```
Now you have a running kdb+tick with two tables quote and trade.

Start another q process by running:
```
q
```
Within the q console enter:
```
h: hopen 5010
h ".u.upd[`trade;(`APPL;117.16f;100i)]"
```
now you have published a trade.

If you want to listen to kdb+tick start a new q process:
```
upd:{[t;x] show x}
h: hopen 5010
h ".u.sub[`;`]"
```

Whenever you publish something you will see it in the console.