# OWLFCAView Protege Tab Plug-in Manual

<a id="OWLFCAViewProtegeTabPluginManual-OWLFCAViewProtégéeTabplug-inManual"></a>

# OWLFCAView Protégée Tab plug-in Manual

**Contents of this Page**

- [Specification 1: For one property](#OWLFCAViewProtegeTabPluginManual-Specification1:Foroneproperty)
- [For all asserted restrictions](#OWLFCAViewProtegeTabPluginManual-Forallassertedrestrictions)
- [Specification 3: For all superclasses](#OWLFCAViewProtegeTabPluginManual-Specification3:Forallsuperclasses)

This manual explains how to use OWLFCAView Tab plug-in For Protégé OWL Ontology.

The OWLFCAView Tab plug-in provides Protégé-2000 users a novel way to visualize their OWL ontologies using the formal concept analysis (FCA) technique. In current specifications, we developed a property-oriented way for the visualization of OWL ontology in Protégé-2000.   
 First of all, please make sure that you are using Protégé-3.1 version. We assume that you are familiar with how to configure a tab plug-in in Protégé platform.

We use an OWL ontology, gpizza.owl, that is also example project used in the Protégé OWL plug-in to demonstrate how to use OWLFCAView Tab plug-in. After opening the example project and configuring the OWLFCAView Tab, you would see the following.

![Protégé OWLFCAView tab.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav08a88d9417cf5298e5d4ace1518a3efb_v1.png)

There are three basic specifications implemented in the current version of our tool. The first one is for one property, the second one for all asserted restrictions and the third one for all superclasses.

<a id="OWLFCAViewProtegeTabPluginManual-Specification1:Foroneproperty"></a>

### Specification 1: For one property

In left panel, there are three radio buttons for specification selection, a Start button, and a text area for processing guidance. To start processing, please select the first radio button For one property, then click the button Start and then you see the following.

![Protégé OWLFCAView tab and Select a Property dialog box.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav42b24f7818bd87c3241340022bd15f6b_v1.png)

A list of the properties of the Pizza ontology is displayed in a panel for selection. Assume that we are interested in the property hasTopping, and select it. After clicking the OK button you see the following.

![Protégé OWLFCAView tab and Select a Class dialog box for a property.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav691601f26e7bf5e8965b01806d5a3b20_v1.png)

A list of the domain classes of property hasTopping is displayed in a panel for selection. Assume that we are interested in the class NamedPizza, and select it. Then after clicking OK button, you would see the following.

![Protégé OWLFCAView tab and Type Selection dialog box.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav8dc8e9194dd429e4397fc96d46e2346c_v1.png)

A panel for restriction type selection is displayed. In the textarea in the left panel, you could also see some message about all subclasses of the class NamedPizza that is used as the formal objects. You could select one of three types including AllValuesFrom, SomeValuesFrom and Others. Assume that we are interested in the type SomeValuesFrom and select it. Then after clicking the OK button, you see a formal context was formed in a cross table as follows.

![Protégé OWLFCAView tab with cross table for a property.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav748009e2ba5afca0269940153631042a_v1.png)

In this formal context, all subclasses of selected domain class NamedPizza are used as formal objects and all fillers of the restriction SomeValuesFrom of the property hasTopping are used as formal attributes. The cross markers in the table show the binary relations between objects and attributes.

By clicking the fifth button above the cross table (Build Lattice), you see a lattice diagram of the formal context as follows.

![Protégé OWLFCAView tab with lattice diagram for a property.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav6212a452596b52e735be4ead2eb7fffd_v1.png)

For selection of the domain class, the users should select a class that has subclasses because we use the subclasses of a selected class as the formal objects. When a class without the subclasses is selected, a warning panel is displayed to warn the users to select another class.

![Warning message Please select a class that has subclasses.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav4f3f3b8d5e42391c2ca082c44f768e20_v1.png)

For the restriction type AllValuesFrom selection, the unionRangeClasses of the selected property are used as the formal attributes.

For the restriction type Others selection, the fillers of the restrictions that are not AllValuesFrom type and SomeValuesFrom type of the selected property are used as the formal attributes.

<a id="OWLFCAViewProtegeTabPluginManual-Forallassertedrestrictions"></a>

### For all asserted restrictions

After selecting the radio button for all asserted restrictions and clicking the button Start, you see a screen like the following.

![Protégé OWLFCAView tab and Select a Class dialog box for all asserted restrictions.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav6679c8ca46ac41748e7c1ad9b60e0b75_v1.png)

After selecting a class, e.g. Pizza here, and clicking the OK button, you see a screen like the following. The figure displays a cross table representing a formal context. The formal context is formed by all subclasses of Pizza class as the formal objects and the fillers of all asserted restrictions defined for the classes as the formal attributes.

![Protégé OWLFCAView tab with cross table for all asserted restrictions.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav25edf14305c5b87225c31fdca724c08a_v1.png)

After clicking the Build Lattice button, you could see a lattice diagram, based on the formal context shown in the cross table.

![Protégé OWLFCAView tab with lattice diagram for all asserted restrictions.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddavee8a76e16e2e91c78f635d2d1cee2604_v1.png)

<a id="OWLFCAViewProtegeTabPluginManual-Specification3:Forallsuperclasses"></a>

### Specification 3: For all superclasses

After selecting the radio button For all superclasses and clicking the button Start, you see a screen like the following.

![Protégé OWLFCAView tab and Select a Class dialog box for all superclasses.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav9fe2f8960fe99ccf59c4e56728fd584a_v1.png)

After selecting a class, e.g. Pizza here, and clicking the OK button, you see a screen like the following. The illustration shows a cross table representing a formal context. The formal context is formed by all subclasses of Pizza class as the formal objects and all superclasses of each selected class as the formal attributes.

![Protégé OWLFCAView tab with cross table for all superclasses.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddave3cd3cd6d8c7f541768032ef0a0f3b15_v1.png)

After clicking the Build Lattice button, you could see a lattice diagram is displayed based on the formal context shown in the cross table.

![Protégé OWLFCAView tab with lattice diagram for all superclasses.](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav03575141f332383c9226c95f99af565f_v1.png)

In current step, we think we only developed a basic model. Several advanced models are under active development.   
 Any questions, please contact Guoqian Jiang (Jiang.Guoqian@mayo.edu ) or Harold R. Solbrig (Solbrig.Harold@mayo.edu ).   
 May 12, 2006

<a id="attachments"></a>

## Attachments:

[worddav08a88d9417cf5298e5d4ace1518a3efb.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav08a88d9417cf5298e5d4ace1518a3efb_v1.png) (image/png)
  
[worddav42b24f7818bd87c3241340022bd15f6b.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav42b24f7818bd87c3241340022bd15f6b_v1.png) (image/png)
  
[worddav691601f26e7bf5e8965b01806d5a3b20.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav691601f26e7bf5e8965b01806d5a3b20_v1.png) (image/png)
  
[worddav8dc8e9194dd429e4397fc96d46e2346c.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav8dc8e9194dd429e4397fc96d46e2346c_v1.png) (image/png)
  
[worddav748009e2ba5afca0269940153631042a.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav748009e2ba5afca0269940153631042a_v1.png) (image/png)
  
[worddav6212a452596b52e735be4ead2eb7fffd.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav6212a452596b52e735be4ead2eb7fffd_v1.png) (image/png)
  
[worddav4f3f3b8d5e42391c2ca082c44f768e20.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav4f3f3b8d5e42391c2ca082c44f768e20_v1.png) (image/png)
  
[worddav6679c8ca46ac41748e7c1ad9b60e0b75.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav6679c8ca46ac41748e7c1ad9b60e0b75_v1.png) (image/png)
  
[worddav25edf14305c5b87225c31fdca724c08a.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav25edf14305c5b87225c31fdca724c08a_v1.png) (image/png)
  
[worddavee8a76e16e2e91c78f635d2d1cee2604.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddavee8a76e16e2e91c78f635d2d1cee2604_v1.png) (image/png)
  
[worddav9fe2f8960fe99ccf59c4e56728fd584a.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav9fe2f8960fe99ccf59c4e56728fd584a_v1.png) (image/png)
  
[worddave3cd3cd6d8c7f541768032ef0a0f3b15.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddave3cd3cd6d8c7f541768032ef0a0f3b15_v1.png) (image/png)
  
[worddav03575141f332383c9226c95f99af565f.png](https://github.com/NCI-Test-Organization/Protege-Space-Test/releases/download/downloads_v1/worddav03575141f332383c9226c95f99af565f_v1.png) (image/png)
