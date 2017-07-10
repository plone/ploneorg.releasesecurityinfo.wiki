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

## Launchpad Fields

* Name*
* Summary*
* Status
  * EXPERIMENTAL : Experimental
  * DEVELOPMENT : Active Development
  * FROZEN : Pre-release Freeze
  * CURRENT : Current Stable Release
  * SUPPORTED : Supported
  * OBSOLETE : Obsolete
  * FUTURE : Future
* Branch (Link in Bazaar, always empty on Plone)
* Release URL pattern (not used for Plone)

## Plone Fields / Schema
* Title*  <-- Name
* display_name* 
* description <-- Summary
* status(options: EXPERIMENTAL, DEVELOPMENT, FROZEN, CURRENT, SUPPORTED, OBSOLETE, FUTURE) <-- Status
* is_development_focus
* branch  <-- Branch
* url_pattern <-- Release URL pattern

## Discussion
The status in Launchpad did not really match our understanding of Status (is this Series getting Bugfix releases, hotfixes), also it did not reflect terms like "Stable" / "Old Stable"


# Release
maps Milestone + Release which is a 1:1 Connection.

## Launchpad Fields Milestone

* Name*
* Code name
* Date Targeted
* Tags
* Summary
* Series

## Launchpad Fields Release

* Milestone for this release*
* Date released*
* Release notes (reST Input)
* Changelog (reST Input)

## Plone Fields / Schema

* Title*
* Codename
* target date
* release date*
* tags
* summary
* series
* release notes
* change log


## Discussion

As Milestone and Releases go one in one on Launchpad we should combine them. 
