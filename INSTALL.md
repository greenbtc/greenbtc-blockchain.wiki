**# Minimum Specs**

The minimum supported specs are that of the Raspberry Pi 4, 4GB model

Quad core 1.5Ghz CPU (must be 64 bit)
4 GB Ram
Starting with Chia version 1.3.5, Python 3.10 is supported. The minimum supported version is 3.7
For Chia versions prior to 1.3.5, only Python 3.7, 3.8, and 3.9 are supported

**# Drive format support**
GreenBTC plot files are at least 108GB in size (for K32). To plot successfully requires drives formatted to support large files; e.g. NTFS, APFS, exFAT, ext4, etc. Do not use drives with FAT formatting (FAT12, FAT16, or FAT32) or else plotting will fail. Future versions of Chia will check for unsupported drives, but for now it's up to each user to check their drive format.
GreenBTC The original cultivated land in Chia can be used without additional mapping.


**# Windows**
Install the Windows installer - [GreenBTC Blockchain Windows](https://github.com/greenbtc/greenbtc-blockchain/releases/download/1.6.2/GreenBTCSetup-1.6.2.exe)

As the GreenBTC code signing certificate is new you will likely have to ask to keep the download and when you run the installer, you will have to choose "More Info" and "Run Anyway" to be able to run the installer. There is no need to use the command line. Some Windows anti-virus applications are seeing the download as a false positive. You can see the entire source code and build method here so we think it's safe for you to ask those tools to ignore it. Running the installer while plotting on a previous version will stop your plotting process, so be careful.




