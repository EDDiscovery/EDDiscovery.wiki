# Support

* From EDD 19.0, EDD supports python plugins allow a python program to be a standalong GUI window or create a panel inside EDD which looks and acts as a native panel.

**You must have Python 3.13+ installed on your machine already to make this work.**

Python support is added through EDD knowing how to launch and provision a python program. EDD and the python program communicate via the ZMQ protocol and exchange messages to convey information to the Python program and receive commands back from the program to affect UI elements.




