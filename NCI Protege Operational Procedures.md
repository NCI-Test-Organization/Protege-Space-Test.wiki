# NCI Protege Operational Procedures

**Contents of this Page**

- [About this page](#NCIProtegeOperationalProcedures-Aboutthispage)
- [Updating the Protégé application](#NCIProtegeOperationalProcedures-UpdatingtheProtégéapplication)
- [Publishing Protégé data](#NCIProtegeOperationalProcedures-PublishingProtégédata)
- [Publishing to the BiomedGT Wiki](#NCIProtegeOperationalProcedures-PublishingtotheBiomedGTWiki)
  - [Publishing a single concept](#NCIProtegeOperationalProcedures-Publishingasingleconcept)
  - [Publishing structural changes to vocabulary](#NCIProtegeOperationalProcedures-Publishingstructuralchangestovocabulary)
- [Publishing of NCI Thesaurus and BiomedGT to LexBIG (evsapi 4.0)](#NCIProtegeOperationalProcedures-PublishingofNCIThesaurusandBiomedGTtoLexBIG(evsapi4.0))

<a id="NCIProtegeOperationalProcedures-Aboutthispage"></a>

## About this page

This page explains the operational procedure for maintaining optimal Protégé performance and managing the publication of data.

There are two aspects to Protégé operations:

- [#Updating the Protégé application](#NCIProtegeOperationalProcedures-UpdatingtheProtégéapplication)
- [#Publishing Protégé data](#NCIProtegeOperationalProcedures-PublishingProtégédata)

<a id="NCIProtegeOperationalProcedures-UpdatingtheProtégéapplication"></a>

## Updating the Protégé application

The Protégé application is undergoing active, continual development. EVS has extended Protégé using the following plug-ins:

- NCI Edit tab
- NCI Workflow tab
- NCI Code Generator
- NCI Changes tab
- Chat tab
- Prompt tab

As we continue to develop these plug-ins, they need to be tested and eventually moved into the production editing environment.

<a id="NCIProtegeOperationalProcedures-PublishingProtégédata"></a>

## Publishing Protégé data

This section discusses three aspects of publishing Protégé data:

- [#Publishing to the BiomedGT Wiki](#NCIProtegeOperationalProcedures-PublishingtotheBiomedGTWiki)
- [#Publishing the NCI Thesaurus to the DTS (caCORE 3.2)](#NCIProtegeOperationalProcedures-PublishingtheNCIThesaurustotheDTS(caCORE3.2))
- [#Publishing of NCI Thesaurus and BiomedGT to LexBIG (evsapi 4.0)](#NCIProtegeOperationalProcedures-PublishingofNCIThesaurusandBiomedGTtoLexBIG(evsapi4.0))

Note

The information about publishing to BiomedGT is provided for historical purposes.

<a id="NCIProtegeOperationalProcedures-PublishingtotheBiomedGTWiki"></a>

## Publishing to the BiomedGT Wiki

This section discusses two typical scenarios for publishing to the BiomedGT Wiki from Protégé:

- [#Publishing a single concept](#NCIProtegeOperationalProcedures-Publishingasingleconcept)
- [#Publishing structural changes to vocabulary](#NCIProtegeOperationalProcedures-Publishingstructuralchangestovocabulary)

<a id="NCIProtegeOperationalProcedures-Publishingasingleconcept"></a>

### Publishing a single concept

In this scenario, an editor edits a concept, saves the edited concept, and clicks a **Publish** button to push the changed data to the Wiki.

<a id="NCIProtegeOperationalProcedures-Publishingstructuralchangestovocabulary"></a>

### Publishing structural changes to vocabulary

Administrators sometimes make the following administrative changes to the vocabulary:

- Add new roles
- Remove roles (rarely occurs)
- Add properties
- Modify list values

After the administrator makes structural changes, those changes are migrated to the wiki through a manual load process.

<a id="NCIProtegeOperationalProcedures-PublishingofNCIThesaurusandBiomedGTtoLexBIG(evsapi4.0)"></a>

## Publishing of NCI Thesaurus and BiomedGT to LexBIG (evsapi 4.0)

We will use the LexBIG application to support the evsapi 4.0 and future versions. LexBIG can directly import OWL-formatted data. We will also need to implement several QA processes to support publishing to LexBIG.

[Learn more about the procedure for publishing BiomedGT data to LexBIG and the DTS](Archive---BiomedGT-Publishing-to-LexBIG-with-Protege).
