Digital Multiplex, DMX for short is a communication protocol used in the lights and events industry. This communication protocol allows for direct communication between our Arduino through the use of a DMX shield to the spotlight used.

The spotlight in use is comprised of 4 channels, each necessary to create our concept. These are:
1. Brightness
2. Red
3. Green
4. Blue

This means that it is important to put the spotlight into DMX mode by pressing mode until you see "d 0 0 1" and then changing input until you see 4 channels.

In our codebase you can see how this is programmed using the [DmxMaster](https://github.com/TinkerKit/DmxMaster) library from Tinkerkit.