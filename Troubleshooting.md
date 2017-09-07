# Common BetrFS Setup Problems and Solutions

In general, when you have problems with BetrFS, it is helpful to look at the output of `dmesg`.

## Failed to create the TokuDB environment, errno -100016

This message is because your kernel is configured to use Transparent Huge Pages.  This is an inherited limitation from the TokuDB code.  We may remove this restriction in the future.

For now, you may set trannsparent huge pages to madvise or never. The MongoDB project has [a good guide](https://docs.mongodb.com/manual/tutorial/transparent-huge-pages/) on doing this with an init script if you don't want to mess with your kernel config.