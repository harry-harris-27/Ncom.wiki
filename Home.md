# NCOM.NET Wiki

Note that much of the content of this Wiki has been extrapolated from OxTS' [NCOM Manual]https://oxts.box.com/s/jovnqyj3lkcht2b2159jefzbt950j1n1)

## What is NCOM?
NCOM is a data format designed by [OxTS](www.oxts.com) for the efficient communication of navigation measurements and other data. It is a very compact format and only includes core measurements, which makes it particularly suitable for inertial navigation systems. NCOM is utilised in many of our products. 

As well as NCOM, OxTS also have an almost identical format called MCOM, which was developed specifically for marine navigation.

OxTS have already provided code written in C that can decode NCOM, and includes routines to rotate many of the outputs into different co-ordinate frames. This repository can be found at [here](www/github.com/OxfordTechnicalSolutions/NCOMdecoder).