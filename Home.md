# Squeezer

Please read the FAQ below before reporting bugs.  Thanks!

## FAQ

### Squeezer crashes when the plug-in is loaded/opened

Squeezer comes with a folder called `squeezer`.  This folder **must** be located in the same folder as the plug-in, so please copy it along and try again!

### Some hosts (FL Studio, Bitwig) do not assign VST2 channels correctly

As an example, a stereo plug-in might only output a mono signal.

VST2 does not support side-chains.  I have found a way around this limitation, but unfortunately some hosts will behave erratically.

VST3 supports side-chains, so if your DAW supports it, use the VST3 plug-ins instead.  As an alternative, I have created VST2 plug-ins without external side-chain inputs.  They are distinguished by the words `no side-chain` in their name and should fix channel-assignment problems.