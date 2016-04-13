# RecoverLzoCorruptFiles


---



---


# Overview

Sometimes the in event of a collector crash or `kill -9 ` the lzo files might get corrupted. I.e the header information was still in memory and did not get flushed to disk.

# Repair

This principle works for lzo, gzip, bzip.

So the data is still there, don't worry, just that as the lzop tool reads the files it reaches the corrupt part and aborts.

If you tell it to send the uncompressed file information to `stdout` then you can still get the good data.

So do
```
 lzop -d -c -f <filename> > myfile.txt
 lzop myfile.txt 
```

```

for i in $(ls *.lzo); do lzop -d -c -f $i > file; lzop -o ../recover/$i file; done

```