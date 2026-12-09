# Data Sources
This document describes the origin of the data used by the Mostonet Anti-Malware Android detection databases.

## Purpose
The databases are intended exclusively for Android malware detection in the Mostonet Anti-Malware project.
The project is open source, free of charge and developed for defensive purposes only.

## Data collection process
The package names and certificate thumbprints are collected by combining publicly available malware 
intelligence sources with metadata obtained from malware analysis.

The resulting data are:

- manually reviewed
- normalized
- deduplicated
- periodically updated

The project does not redistribute malware samples.

## Primary Sources

### Zimperium IOC
Public Android malware hashes published by Zimperium.
https://github.com/Zimperium/IOC

### MalwareBazaar
Public Android malware samples and hashes published by abuse.ch.
https://bazaar.abuse.ch/

### Doctor Web
Public Android malware samples and hashes published by DoctorWeb LTD
https://github.com/DoctorWebLtd/malware-iocs/tree/master

### ESET
Public Android malware samples and hashes published by ESET
https://github.com/eset/malware-ioc

### AssoEchap
Public indicators related to Android stalkerware.
https://github.com/AssoEchap/stalkerware-indicators



## Metadata Retrieval
When publicly available malware hashes are available, metadata such as:

- Android package name
- signing certificate thumbprint

may be obtained through malware analysis resources, including VirusTotal Public API, 
or manually through publicly accessible malware analysis pages.
The collected metadata are then manually verified before inclusion in the project databases.

## Attribution
This project is grateful to the organizations and researchers maintaining the public resources listed above.
If any attribution is incomplete or if a data source requires additional acknowledgment, 
please open an Issue or contact the maintainer. 
Appropriate corrections will be made promptly.

## Contact
info@mostonet.it
