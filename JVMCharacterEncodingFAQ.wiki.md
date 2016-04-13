# JVM Character Encoding FAQ




## ` MalformedInputException `

I got this error from reading text files on the some of app servers:
```
java.nio.charset.MalformedInputException: Input length = 1
        at java.nio.charset.CoderResult.throwException(CoderResult.java:260)
        at sun.nio.cs.StreamDecoder.implRead(StreamDecoder.java:319)
        at sun.nio.cs.StreamDecoder.read(StreamDecoder.java:158)
        at java.io.BufferedReader.fill(BufferedReader.java:136)
        at java.io.BufferedReader.readLine(BufferedReader.java:299)
        at java.io.BufferedReader.readLine(BufferedReader.java:362)
```
So here is the explanation:
The default charsets for java version "1.6.0\_14" is:
charsets: UTF-8 decoder: sun.nio.cs.UTF\_8$Decoder@20cf2c80

For java version "1.6.0\_20" its:
charsets: ISO-8859-1 decoder: sun.nio.cs.ISO\_8859\_1$Decoder@7d8a992f

Now if use use UTF-8 i.e the default on java 1.6.0\_14 and get any german characters in the file like I did i.e Stiftsgrüner you’ll kindly receive the error above if you read a file like this:
```
Charset chars = Charset.defaultCharset();

RandomAccessFile randFile = new RandomAccessFile(file, "r");
FileChannel channel = randFile.getChannel();
BufferedReader reader = new BufferedReader(new InputStreamReader(Channels.newReader(channel, chars, -1)
```

Solution:

Now if you use
```
BufferedReader reader = new BufferedReader(new InputStreamReader(Channels.newInputStream(channel)));
```
Or
if you use the jvm command line option
` -Dfile.encoding=ISO-8859-1 `

the error goes away.