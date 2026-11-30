# NCI Protege 1.4.1 Release Notes

<a id="NCIProtege1.4.1ReleaseNotes-NCIProtégé1.4.1ReleaseNotes"></a>

# NCI Protégé 1.4.1 Release Notes

**Contents of this Page**

- [Product Changes](#NCIProtege1.4.1ReleaseNotes-ProductChanges)
- [New Feature Highlights](#NCIProtege1.4.1ReleaseNotes-NewFeatureHighlights)
- [List of New Features](#NCIProtege1.4.1ReleaseNotes-ListofNewFeatures)
- [List of Bug Fixes](#NCIProtege1.4.1ReleaseNotes-ListofBugFixes)
- [Other Items Closed](#NCIProtege1.4.1ReleaseNotes-OtherItemsClosed)
- [CORE Product Dependencies](#NCIProtege1.4.1ReleaseNotes-COREProductDependencies)
- [Release History](#NCIProtege1.4.1ReleaseNotes-ReleaseHistory)

National Cancer Institute Center for Bioinformatics   
Protege 1.4.1 Release Notes   
28 January 2010

<a id="NCIProtege1.4.1ReleaseNotes-ProductChanges"></a>

## Product Changes

The objective of this release of Protege 1.4.1 is to provide bugs fixes found in previous. Protege releases as well as completing a feature request for formatting of the complex properties and improving performance for batch edits.

<a id="NCIProtege1.4.1ReleaseNotes-NewFeatureHighlights"></a>

## New Feature Highlights

- 2948: Object properties available in role construction dialog are restricted according to the domain of the class that the role is being asserted on

- 6082: Forward and Backward navigation buttons have been enabled in the NCIEditTab.

- 16121: Buttons to make a class Defined or Primitive have been added to the NCIEditTab. If the entire list of Necessary conditions is to be made Necessary and Sufficient, the conditions don't need to be made defining one at a time, pressing the appropriate button makes all these conditions N&S. The same applies to making a class primitive starting from a defined class. Individual conditions can still be made either defining or non-defining as necessary.

- 21375: Internal format of complex properties has been modified. An xml schema is now used to specify the format. This affects batch editing jobs that include complex properties. The format to use for DEFINITION and ALT_DEFINITION in a batch edit is:

&lt;ncicp:ComplexDefinition xmlns:ncicp="http://ncicb.nci.nih.gov/xml/owl/EVS/ComplexProperties.xsd#"&gt;&lt;ncicp:def-definition&gt;Text of DEFINITION.&lt;/ncicp:def-definition&gt;&lt;ncicp:def-source&gt;NCI or some other&lt;/ncicp:def-source&gt;&lt;ncicp:attr&gt;some attribution&lt;/ncicp:attr&gt;&lt;ncicp:Definition_Reviewer_Name&gt;Someone's name&lt;/ncicp:Definition_Reviewer_Name&gt;&lt;ncicp:Definition_Review_Date&gt;a date in YYMMDD format&lt;/ncicp:Definition_Review_Date&gt;&lt;/ncicp:ComplexDefinition&gt;

If no attribution is required the entire set of tags can be eliminated from the above. And the format for a FULL_SYN is:

&lt;ncicp:ComplexTerm xmlns:ncicp="http://ncicb.nci.nih.gov/xml/owl/EVS/ComplexProperties.xsd#"&gt;&lt;ncicp:term-name&gt;some term&lt;/ncicp:term-name&gt;&lt;ncicp:term-group&gt;PT or another type&lt;/ncicp:term-group&gt;&lt;ncicp:term-source&gt;NCI or another source&lt;/ncicp:term-source&gt;&lt;ncicp:source-code&gt;some code&lt;/ncicp:source-code&gt;&lt;/ncicp:ComplexTerm&gt;

If no source code is required the entire set of tags can be eliminated from the above.

<a id="NCIProtege1.4.1ReleaseNotes-ListofNewFeatures"></a>

## List of New Features

| GForge number   (hyperlinked) | Brief description of item |
| --- | --- |
| [18997](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=18997&group_id=174&atid=822) | Protege tab for reasoning server administration (including status information and kb reload) |
| [22870](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=22870&group_id=174&atid=822) | Would like to do 'property present' LQT queries with object properties |
| [2948](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=2948&group_id=174&atid=822) | Domain and Range checks on property restrictions at edit time |
| [23003](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23003&group_id=174&atid=822) | Not able to have a NOT query in the nested query |
| [23297](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23297&group_id=174&atid=822) | Restrict access to OWLClasses tab |
| [23516](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23516&group_id=174&atid=822) | the changes ontology sees changes involving internal protege classification slots (e.g. protege:inferredSuperclassOf) |
| [21375](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=21375&group_id=174&atid=822) | Use of parseType=Literal for complex properties |
| [18533](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=18533&group_id=174&atid=822) | Changes Tab does not reflect items created in Batch Load |
| [16324](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=16324&group_id=174&atid=822) | Need indication of classifier run |
| [16121](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=16121&group_id=174&atid=822) | Button to make a concept defined |
| [6082](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=6082&group_id=174&atid=822) | BACK and FORWARD Buttons |

<a id="NCIProtege1.4.1ReleaseNotes-ListofBugFixes"></a>

## List of Bug Fixes

| GForge number   (hyperlinked) | Brief description of item |
| --- | --- |
| [24801](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=24801&group_id=174&atid=822) | Focus of editor switches while creating restrictions |
| [22400](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=22400&group_id=174&atid=822) | LQT results don't have search criteria appended at the end of the file. |
| [22680](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=22680&group_id=174&atid=822) | Restrictions added flagged as changes to Restriction classes in Prompt |
| [24503](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=24503&group_id=174&atid=822) | LQT nested query causes error dialog |
| [24435](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=24435&group_id=174&atid=822) | fitering inherited restrictions |
| [24343](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=24343&group_id=174&atid=822) | Cannot edit restriction that has an apostrophe in the filler value |
| [24301](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=24301&group_id=174&atid=822) | Add Individual button should only be enabled when hasValue is selected |
| [23284](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23284&group_id=174&atid=822) | Batch edit to delete associations needs full association rdfs:ID |
| [24196](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=24196&group_id=174&atid=822) | Restore nci-specific export function in inferred tree widget |
| [19404](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=19404&group_id=174&atid=822) | Link which opens when an unstructured proposal is imported, opens an xml. |
| [20587](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=20587&group_id=174&atid=822) | infinite loop in Report Writer |
| [22969](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=22969&group_id=174&atid=822) | Report Writer fails on rerun after a cancel |
| [22984](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=22984&group_id=174&atid=822) | null pointer in Protege OWL layer |
| [23006](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23006&group_id=174&atid=822) | Can't change tabs unless focus is on a concept |
| [23204](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23204&group_id=174&atid=822) | After split one of the classes ended up with owl:thing as the only parent |
| [23276](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23276&group_id=174&atid=822) | In Copy pane, the Preferred_Name and PT are automatically sync'ed with an improper AQ. |
| [23431](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23431&group_id=174&atid=822) | Editing a role with Cardinality requires reselecting Cardinality |
| [23529](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23529&group_id=174&atid=822) | Report Writer shows anon class defined by conjunction of NandS |
| [23716](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23716&group_id=174&atid=822) | Report Writer incapable of generate completed report |
| [23613](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23613&group_id=174&atid=822) | CompleteableCache throws a nullpointer exception |
| [23057](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23057&group_id=174&atid=822) | Lucene indexing failure with database data |
| [23631](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23631&group_id=174&atid=822) | Refresh of screen after classification slow and using up desktop resources |
| [22879](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=22879&group_id=174&atid=822) | BatchEditor gives a false positive |
| [23530](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23530&group_id=174&atid=822) | Cannot edit the concept from workflow |
| [23969](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23969&group_id=174&atid=822) | Batch edit takes a long time |
| [22434](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=22434&group_id=174&atid=822) | database accumulates garbage over a period of time |
| [22405](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=22405&group_id=174&atid=822) | NPE when selecting row from PROMPT differences table |
| [20018](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=20018&group_id=174&atid=822) | During a batch edit a new definition is accepted even without the qualifiers. |
| [13586](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=13586&group_id=174&atid=822) | Can the Read-Only view look like the Review pane (have one page with all class info)? |
| [22781](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=22781&group_id=174&atid=822) | Protege 1.4 loads ndf-rt with exceptions, property tab has the ugly widget |
| [15632](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=15632&group_id=174&atid=822) | Inability to reject and/or ignore suggestions from the classifier |
| [22786](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=22786&group_id=174&atid=822) | Expands the first top level node under owl:Thing when add Restriction |
| [23495](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=23495&group_id=174&atid=822) | Slow performance when creating new concepts including split and copy |

<a id="NCIProtege1.4.1ReleaseNotes-OtherItemsClosed"></a>

## Other Items Closed

The defects in the following list were not reproducible, or were fixed as a by-product of refactoring, or were related to configuration setup.

| GForge number   (hyperlinked) | Brief description of item |
| --- | --- |
| [24781](https://gforge.nci.nih.gov/tracker/?func=detail&group_id=174&aid=24781&atid=822) | Legacy_Concept_Name issues |
| [23545](https://gforge.nci.nih.gov/tracker/?group_id=174&atid=822&func=detail&aid=23545) | ReadCommited Cache throws a nullpointer exception. |
| [23998](https://gforge.nci.nih.gov/tracker/?group_id=174&atid=822&func=detail&aid=23998) | (duplicate of 24360 ) Runtime errors during batch edit |
| [21685](https://gforge.nci.nih.gov/tracker/?group_id=174&atid=822&func=detail&aid=21685) | Imports ontologies through the metadata tab is not working |
| [19046](https://gforge.nci.nih.gov/tracker/?group_id=174&atid=822&func=detail&aid=19046) | Error editing concepts from workflow with changes in ConceptType |
| [6067](https://gforge.nci.nih.gov/tracker/?group_id=174&atid=822&func=detail&aid=6067) | rethink and redesign workflow of pre-merge/pre-retire |
| [18033](https://gforge.nci.nih.gov/tracker/?group_id=174&atid=822&func=detail&aid=18033) | Make Changes tab show login and log out |  |
| [23818](https://gforge.nci.nih.gov/tracker/?func=detail&group_id=174&aid=23818&atid=822) | popup windows are inaccessible in Citrix protege |  |
| [22101](https://gforge.nci.nih.gov/tracker/index.php?func=detail&aid=22101&group_id=174&atid=822) | Wrong Starting Point for Add/Edit Parent Class -- dup 22786 |

<a id="NCIProtege1.4.1ReleaseNotes-COREProductDependencies"></a>

## CORE Product Dependencies

No caCORE dependencies. This software is used for editing and maintaining NCI Thesaurus and BiomedGT

<a id="NCIProtege1.4.1ReleaseNotes-ReleaseHistory"></a>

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
