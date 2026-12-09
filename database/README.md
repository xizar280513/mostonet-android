
## Mostonet Anti-Malware for Android

Mostonet Anti-Malware is a free Android security project focused on protecting users 
against malware, spyware, stalkerware and abusive monitoring applications (Watchware).

Originally derived from LibreAV under the GNU GPL-3.0 license, the project has progressively 
evolved through the introduction of original threat intelligence, heuristic analysis, 
machine learning techniques and continuously maintained Android detection databases.

The project follows a privacy-first philosophy: 
all security analysis is performed locally on the device 
without cloud scanning, telemetry or advertising.

This repository contains the Threat Intelligence information used by 
Mostonet Anti-Malware for Android, available on the Google Play Store,
from: https://play.google.com/store/apps/details?id=com.mostonet.antimalware

and by Mostonet ADB Remover, which can be used from the 
Windows Terminal in emergency situations then malicious App
cannot be removed by standard AV and downloaded from:
https://www.mostonet.it/prg/emr/mostonet_adb_remover.zip

For performance reasons, Mostonet ADB Remover currently includes updated 
definitions designed to remove only stalkerware.
However, an experienced user can easily edit the database (emr_database.txt) 
to include additional app names before starting the ADB removal process. 
This is useful if you want to remove a specific persistent malicious app not 
included in the database.

This information contains signatures for the latest zero-day threats 
not present in the original database included by default in the actual 
product version: 3.0.3 (available on Google Play Store).

This database contains updated information for the following threats:

- malware
- stalkerware
- abusive monitoring apps


## Data Sources
Information about the origin and maintenance of the detection databases is available in [DATA_SOURCES.md](DATA_SOURCES.md).


## Methodology
Information on how data is processed (deduplication, inclusion/exclusion criteria, updates, false positive management, etc.) 
can be found in [METHODOLOGY.md](METHODOLOGY.md).


## Transparency
The malware detection databases are built from publicly available Android malware intelligence sources.
For details about the collection methodology and data attribution, see [DATA_SOURCES.md](DATA_SOURCES.md).


## Security
Information on how to responsibly report:
- false positives;
- false negatives;
- new indicators of compromise (IoC);
- vulnerabilities found in the project can be found in [SECURITY.md](SECURITY.md).


## Contributing
Information on how to contributing by reporting false positive and many other issue
can be found in [CONTRIBUTING.md](CONTRIBUTING.md).


## Source Code Availability
Mostonet Anti-Malware is an independent Android security project originally 
derived from LibreAV (GPL-3.0) and continuously extended with original threat intelligence, 
heuristic analysis, machine learning research and dedicated Watchware/Stalkerware 
detection capabilities.

In compliance with the GNU General Public License version 3 (GPL-3.0), 
the complete corresponding source code of the current release is 
publicly available and can be downloaded from:
https://www.mostonet.it/prg/and/Source_GPL3_Mostonet_Android.zip

Actually the published source code corresponds to the version that will 
shortly be approved on Google Play and made available to everyone.
The project remains actively maintained and continuously improved through:

Organizations, researchers, and security professionals interested in examining 
the project can conduct a source code audit 
or find further information in the quick start guide located at:
https://www.mostonet.it/prg/and/guide_mst_av_android_en-us.pdf


## Disclaimer
Mostonet Anti-Malware for Android is a free, non-commercial security project developed to 
help users identify known Android malware and other potentially harmful applications.

Although every reasonable effort is made to maintain accurate, reliable and up-to-date detection databases, 
no security software can guarantee the detection of every threat or the complete absence 
of false positives or false negatives.

The application is provided **"as is"**, without warranties or guarantees of any kind, either express or implied.

Mostonet Anti-Malware is intended to provide an additional layer of protection and should not be considered 
a replacement for Android's built-in security features, regular software updates, responsible user practices, 
or professional security solutions where appropriate.

Users are solely responsible for evaluating the information provided by the 
application and for any decisions or actions taken based on its results.

Before removing, disabling or otherwise acting upon a reported application, users should independently 
verify the findings whenever possible.

The project maintainer shall not be liable for any direct, indirect, incidental or consequential damages 
arising from the use of, or inability to use, the software or its detection databases, 
to the maximum extent permitted by applicable law.

By using Mostonet Anti-Malware, users acknowledge and accept the limitations inherent 
in malware detection software and agree to use the application at their 
own discretion and responsibility.
