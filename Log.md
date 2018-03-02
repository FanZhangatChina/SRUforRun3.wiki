yum search firefox  
yum update firefox.x86_64


DATE version: https://alice-daq.web.cern.ch/products/date-downloads

https://alice-daq.web.cern.ch/products/date-installation-and-configuration

https://alice-daq.web.cern.ch/products/howto-configure-alice-daq-yum-repository

http://research2.fit.edu/hep_labA/documents/DATEInstallation.pdf

Freshly install SLC6 from network boot.
Select default 'Software development workstation' SLC6.3 install.
Settings:
 - enable AFS
Reboot, wait updates to be applied, reboot again, etc.
 
Then, to setup DATE...
 
*** as user root:
 
# install dependencies