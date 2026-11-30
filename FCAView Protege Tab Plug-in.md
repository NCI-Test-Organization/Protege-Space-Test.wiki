# FCAView Protege Tab Plug-in

<a id="FCAViewProtegeTabPlugin-FCAViewProtégéTabPlug-in"></a>

# FCAView Protégé Tab Plug-in

<a id="FCAViewProtegeTabPlugin-ContentsofthisPage"></a>

**Contents of this Page**

- [Introduction](#FCAViewProtegeTabPlugin-Introduction)
  - [FCAView Tab for core Protégé ontology](#FCAViewProtegeTabPlugin-FCAViewTabforcoreProtégéontology)
  - [OWLFCAView Tab for Protégé OWL ontology](#FCAViewProtegeTabPlugin-OWLFCAViewTabforProtégéOWLontology)
- [Downloads](#FCAViewProtegeTabPlugin-Downloads)
- [Documentation](#FCAViewProtegeTabPlugin-Documentation)
- [Level of Support](#FCAViewProtegeTabPlugin-LevelofSupport)
- [License](#FCAViewProtegeTabPlugin-License)
- [References](#FCAViewProtegeTabPlugin-References)

<a id="FCAViewProtegeTabPlugin-Introduction"></a>

## Introduction

FCAView Tab plug-in provides [Protégé](Home) users a novel way to visualize their ontologies using the formal concept analysis (FCA) technique.

FCA, a mathematical approach to data analysis based on lattice theory, has been advocated to support ontology building in several studies. Generally speaking, there are three elements to form a formal context: a set of formal objects, a set of formal attributes and the binary relations between them. The formal context is usually formed using a cross table, and graphically it also can be visualized using a lattice diagram. The two ways contain the same information about the formal context.

In the FCAView Tab, we hooked the protégé-2000 with an open source software [Concept Explorer](http://sourceforge.net/projects/conexp) version 1.2. We developed two versions of visualization tools as follows.

<a id="FCAViewProtegeTabPlugin-FCAViewTabforcoreProtégéontology"></a>

### FCAView Tab for core Protégé ontology

In the FCAView Tab, we assume that the instances (i.e. the formal objects) of a class in protégé-2000, together with its own slots (i.e. the formal attributes), could form a formal context that would interests the users. In particular, two kinds of formal context can be formed: 1) the instances of a class with its slots in Boolean type; 2) the instances of a class with its slots in Multiple Instance type.

![screenshot illustrating instances of a class with its slots in Boolean type](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/Fcaview_screenshot01_v1.jpg)
  
![screenshot illustrating instances of a class with its slots in Multiple Instance type](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/Fcaview_screenshot02_v1.jpg)

<a id="FCAViewProtegeTabPlugin-OWLFCAViewTabforProtégéOWLontology"></a>

### OWLFCAView Tab for Protégé OWL ontology

In the OWLFCAView Tab, we developed a property-oriented way for visualization of OWL ontology in Protégé-2000. There are three basic specifications implemented in current version of our tool. The first perspective focused on one of the properties in a selected set of the classes. Here, the selected set of the classes was used as the formal objects and the fillers of the restriction of the selected property were used as the formal attributes. The second perspective focused on all asserted restrictions in a selected set of the classes. Here, the selected set of the classes was used as the formal concepts and the fillers of all asserted restrictions defined for the classes were used as the formal attributes. The third persepctive focused on all super-classes of a selected set of the classes. Here, the selected set of the classes was used as the formal objects and the super-classes of each class were used as the formal attributes.

![screenshot illustrating one perspective](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/Fcaview_screenshot03_v1.jpg)
  
![screenshot illustrating one perspective](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/Fcaview_screenshot04_v1.jpg)

<a id="FCAViewProtegeTabPlugin-Downloads"></a>

## Downloads

The FCAView Tab plug-in (Ver 1.0) can be [downloaded](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/Edu.mayo.bmi.fcaviewtab_v1.zip). Last updated: May 12, 2006.

The OWLFCAView Tab plug-in (Ver 1.1) can be [downloaded](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/Edu.mayo.bmi.owlfcaviewtab_v1.zip). Last updated: May 12, 2006.

<a id="FCAViewProtegeTabPlugin-Documentation"></a>

## Documentation

The FCAView Tab plug-in is only compiled for protégé-3.0. A manual is [provided](FCAView-Protege-Tab-Plugin-Manual) and an example project can be [downloaded](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/Fcaviewexample_v1.zip).

The OWLFCAView Tab plug-in is only compiled for protégé-3.1. A manual is [provided](OWLFCAView-Protege-Tab-Plug-in-Manual).

<a id="FCAViewProtegeTabPlugin-LevelofSupport"></a>

## Level of Support

The FCAView Tab plug-in is developed and maintained by Guoqian Jiang. We would like to obtain any comments and advice from you.

Any questions about the tab, please contact to: [Guoqian Jiang](mailto:jiang.guoqian@mayo.edu) or [Harold R. Solbrig](mailto:Solbrig.Harold@mayo.edu), Division of Biomedical Informatics, Mayo Clinic, Rochester, MN.

<a id="FCAViewProtegeTabPlugin-License"></a>

## License

The FCAView Tab plug-in will become open source soon.

<a id="FCAViewProtegeTabPlugin-References"></a>

## References

Jiang G, et al. Context-based ontology building support for clinical domains using formal concept analysis. Int J Med Inform. 2003 Aug;71(1):71-81. ([PubMed citation](http://www.ncbi.nlm.nih.gov/pubmed/12909160?dopt=Abstract))

Jiang G, et al. Concept-oriented view generation for clinical data using formal concept analysis. Proceedings of JCMI2004,Nagoya, Japan, November, 2004.

Jiang G, et al. FCAViewTab: A concept-oriented view generation tool for clinical data using formal concept analysis. Proceedings of the 8th International Protégé Conference, Madrid, Spain, July, 2005. ([abstract](http://protege.stanford.edu/conference/2005/submissions/abstracts/accepted-abstract-jiang.pdf)) ([slides](http://protege.stanford.edu/conference/2005/slides/7.4_FCAView%20Tab-Jiang.pdf))

Jiang G, et al. Formalizing the International Classification of Functioning, Disability, and Health (ICF) using Formal Concept Analysis (FCA). AMIA Annu Symp Proc. 2007 Oct 11:994. ([PubMed citation](http://www.ncbi.nlm.nih.gov/pubmed/18694094?dopt=Abstract))

Jiang G, et al. Auditing the semantic completeness of SNOMED CT using formal concept analysis. J Am Med Inform Assoc. 2009 Jan-Feb;16(1):89-102. Epub 2008 Oct 24.([PubMed citation](http://www.ncbi.nlm.nih.gov/pubmed/18952949?dopt=Abstract))

Jiang G, et al. Formalizing ICD coding rules using Formal Concept Analysis. J Biomed Inform. 2009 Feb 21. Epub ahead of print. ([PubMed citation](http://www.ncbi.nlm.nih.gov/pubmed/19236957?dopt=Abstract))

<a id="attachments"></a>

## Attachments:

[Fcaview_screenshot04.jpg](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/Fcaview_screenshot04_v1.jpg) (image/jpeg)
  
[Fcaview_screenshot02.jpg](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/Fcaview_screenshot02_v1.jpg) (image/jpeg)
  
[Fcaview_screenshot01.jpg](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/Fcaview_screenshot01_v1.jpg) (image/jpeg)
  
[Fcaview_screenshot03.jpg](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/Fcaview_screenshot03_v1.jpg) (image/jpeg)
