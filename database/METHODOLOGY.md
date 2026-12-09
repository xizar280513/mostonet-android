# Methodology

## Overview
This document describes the methodology used to build and maintain the malware detection databases used by Mostonet Anti-Malware for Android.
The project's objective is to provide a free, lightweight and transparent malware detection database for defensive purposes.

# Detection Philosophy
Mostonet Anti-Malware uses a signature-based approach based on known malicious indicators.
The project focuses on maintaining a high-quality database of Android malware identifiers while minimizing false positives through manual review.
The detection databases are periodically updated and distributed together with the application.


# Database Components
The detection database currently includes indicators such as:

- Android package names
- Android application signing certificate thumbprints
- Stalkerware indicators
- Additional malware identifiers when considered reliable

Each database is maintained independently.


# Data Collection

Candidate indicators originate from publicly available malware intelligence sources described in DATA_SOURCES.md.
The collection process combines:

- public malware hashes
- publicly documented malware reports
- malware analysis metadata
- publicly available threat intelligence

No malware samples are redistributed by this project.


# Metadata Extraction
When a malware sample is publicly identifiable through its hash, metadata may be obtained from malware analysis platforms.
Typical metadata include:

- package name
- signing certificate thumbprint
- application information useful for malware identification

Metadata extraction may be automated or performed manually depending on the source.


# Validation Process
Before an indicator is included in the detection database, it is manually reviewed whenever possible.
The review process aims to:

- remove duplicate entries
- normalize package names
- verify consistency
- reduce false positives

Indicators considered unreliable or insufficiently verified are excluded.

---

# Database Maintenance
The databases are continuously maintained.
Maintenance activities include:

- removal of obsolete entries
- correction of inaccurate information
- normalization improvements
- inclusion of newly verified malware indicators

# False Positive Policy

Reducing false positives is considered a primary objective.
Whenever a false positive is reported:

1. the report is investigated;
2. the indicator is verified;
3. the database is corrected if necessary.

Community reports are welcome.


# Transparency
Mostonet Anti-Malware aims to be as transparent as possible regarding its detection methodology.
Data sources are documented in DATA_SOURCES.md.
Questions, suggestions and attribution requests are always welcome.

# Responsible Use
The project is intended exclusively for:

- malware detection
- security research
- educational purposes

It is not intended to facilitate offensive activities.

---

# Contact
info@mostonet.it
