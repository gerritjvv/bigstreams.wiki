# Streams and LZO Compression



# Introduction

LZO currently is the fastest compression algorithm known and therefore the recommended compression algorithm to use with streams.

Unfortunately (and fortunately ) its licensed under GPL and therefore cannot be directly distributed in any other licensed projects.  For this reason we've started a separate project http://code.google.com/p/hadoop-gpl-packing/ that contains an easy to install rpm or deb package. This package will make the java jar and native java bindings available on the machine its installed on.

Using the lzo codecs via another installed package that is done so by the installer does not conflict with the GPL license and allows streams to be an Apache licensed project.

# How to

Please follow the instructions on the http://code.google.com/p/hadoop-gpl-packing/ site.