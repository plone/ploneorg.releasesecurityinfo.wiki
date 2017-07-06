The addon ploneorg.releasesecurityinfo should consist of 6 Content Types:

* ReleaseFolder (reflects Launchpad Project)
* ReleaseSeries (reflects Launchpad Series)
* Release (reflects Launchpad Milestone + Release)
* HotfixFolder
* Hotfix
* Vulnerability

note: * indicates required fields

# ReleaseFolder
maps to Launchpad Project, container for ReleaseSeries

* project_name*


# ReleaseSeries
maps to Series in Launchpad, container for Release

* Title*
* display_name*
* description
* status(options: EXPERIMENTAL, DEVELOPMENT, FROZEN, CURRENT, SUPPORTED, OBSOLETE, FUTURE)
* is_development_focus
* branch
* url_pattern

# Release
maps Milestone + Release which is a 1:1 Connection.

* Title*
* Codename
* active(bool)
* release date
* tags
* description


