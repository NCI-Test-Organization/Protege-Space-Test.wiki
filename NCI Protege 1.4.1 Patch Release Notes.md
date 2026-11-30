# NCI Protege 1.4.1 Patch Release Notes

<a id="NCIProtege1.4.1PatchReleaseNotes-NCIProtégé1.4.1PatchReleaseNotes"></a>

# NCI Protégé 1.4.1 Patch Release Notes

**Contents**

- [Product Changes](#NCIProtege1.4.1PatchReleaseNotes-ProductChanges)
- [New Feature Highlights](#NCIProtege1.4.1PatchReleaseNotes-NewFeatureHighlights)
- [Behavior to be Aware Of](#NCIProtege1.4.1PatchReleaseNotes-BehaviortobeAwareOf)
- [List of New Features](#NCIProtege1.4.1PatchReleaseNotes-ListofNewFeatures)
- [List of Bug Fixes](#NCIProtege1.4.1PatchReleaseNotes-ListofBugFixes)
- [Other Items Closed](#NCIProtege1.4.1PatchReleaseNotes-OtherItemsClosed)
- [CORE Product Dependencies](#NCIProtege1.4.1PatchReleaseNotes-COREProductDependencies)
- [Release History](#NCIProtege1.4.1PatchReleaseNotes-ReleaseHistory)

National Cancer Institute Center for Bioinformatics   
Protege 1.4.1 Patch Release Notes   
26 February 2010

<a id="NCIProtege1.4.1PatchReleaseNotes-ProductChanges"></a>

## Product Changes

The main objective of this patch release of Protégé 1.4.1 is to provide fixes to performance bugs found after the initial release of NCI Protégé 1.4.1 to production. This patch release maintains acceptable performance levels when the size of the Change Ontology increases to unusually high levels (e.g. after multiple batch loads and batch edits).

<a id="NCIProtege1.4.1PatchReleaseNotes-NewFeatureHighlights"></a>

## New Feature Highlights

No additional features were included as part of this release.

<a id="NCIProtege1.4.1PatchReleaseNotes-BehaviortobeAwareOf"></a>

## Behavior to be Aware Of

[GF22902](https://gforge.nci.nih.gov/tracker/?group_id=174&atid=822&func=detail&aid=22902) - You are able to add roles and individuals even though they are pre-merged. You can still edit premerged concepts.

[GF26478](https://gforge.nci.nih.gov/tracker/?group_id=174&atid=822&func=detail&aid=26478) - Cannot add role after editing a parent due to loss of focus in class browser

WORKAROUND:  
When you re-select the concept in the "Class Browser" the "Create a Role" dialog will appear as intended and with no error. This is a Workaround for this issue.

<a id="NCIProtege1.4.1PatchReleaseNotes-ListofNewFeatures"></a>

## List of New Features

| GForge number   (hyperlinked) | Brief description of item |
| --- | --- |
| None | None |

<a id="NCIProtege1.4.1PatchReleaseNotes-ListofBugFixes"></a>

## List of Bug Fixes

| GForge number   (hyperlinked) | Brief description of item |
| --- | --- |
| [23517](https://gforge.nci.nih.gov/tracker/?group_id=174&atid=822&func=detail&aid=23517) | ChAO is slow working with over 57000 changes |
| [26154](https://gforge.nci.nih.gov/tracker/?group_id=174&atid=822&func=detail&aid=26154) | Performance does not seem to be as robust as it was in UAT |
| [26131](https://gforge.nci.nih.gov/tracker/?group_id=174&atid=822&func=detail&aid=26131) | NIH user name is displayed in slot of DEFINITION |

<a id="NCIProtege1.4.1PatchReleaseNotes-OtherItemsClosed"></a>

## Other Items Closed

The defects in the following list were not reproducible, or were fixed as a by-product of refactoring, or were related to configuration setup.

| GForge number   (hyperlinked) | Brief description of item |
| --- | --- |
| None | None |

<a id="NCIProtege1.4.1PatchReleaseNotes-COREProductDependencies"></a>

## CORE Product Dependencies

No caCORE dependencies. This software is used for editing and maintaining NCI Thesaurus and BiomedGT

<a id="NCIProtege1.4.1PatchReleaseNotes-ReleaseHistory"></a>

## Release History

| Release | Date |
| --- | --- |
| 1.0 | Jun 07 |
| 1.1 | Sept 07 |
| 1.2.0 | Dec 07 |
| 1.2.1 | Feb 08 |
| 1.2.2 | May 08 |
| 1.2.3 | Jul 08 |
| 1.2.3 Patch | Aug 08 |
| 1.3.0 | Mar 09 |
| 1.4.0 | Sep 09 |
| 1.4.1 | Jan 10 |
| 1.4.1 Patch | Feb 10 |
