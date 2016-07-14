# Welcome to the compVision wiki! #

Hopefully I'll find some time to write tutorials and extensive documentation for this project.

### Basics ###
This project uses OpenCV and Numpy. Future integration with EPICS is expected, allowing Beamline scientists to fetch images directly from the Servers that host them, thus automating the process for many sub-applications.
The idea came from my mentor at Brookhaven National Lab, Kaz Gofron, who, as a part of my summer internship appointment at NSLS-2, asked me to create computer vision software to analyze grippers on one of the beamlines. 

I decided that since many OpenCV techniques are not one-liners, and given that the user base for this project could be scientists that are not experienced with python or OpenCV, I decided to make a flexible wrapper module to OpenCV, named cvlib. The idea is to allow full access to all parameters for OpenCV functions while handling most of the pre-processing and arguments myself, via wrapper functions and optional arguments. This allows a complete reduction in code, along with useful methods to streamline the use of cv here at NSLS-2.

I worked on this project as a part of my SULI Internship appointment at the NSLS-2 10-ID Inelastic X-ray Scattering Beamline. People who I worked with include: Kaz Gofron, Yong Cai, Alessandro Cunsolo, and Alexy Suvorov.

### Links ###
http://www.opencv.org/

https://www.bnl.gov/ps/beamlines/beamline.php?b=IXS
