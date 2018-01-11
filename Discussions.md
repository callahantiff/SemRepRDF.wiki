# BLAH Discussions

[Hackathon Goals/To-Do List](https://github.com/callahantiff/SemRepRDF/wiki/To-Do-List)

## Day 1: Wednesday, January 10th, 2018
After presenting the proposed work I engaged in discussion with Lars Juhl-Jensen regarding UMLS licensing. Specifically, we discussed different options for converting the SemRep annotations into a resource that could be open for public download without violating the UMLS license agreement. From this discussion, I have decided to generate two different versions of annotations (see details below). This approach is favorable in that it allows me to complete the project I initially proposed, resulting in the generation of a linked resource in compliance with UMLS licensing as well as developed a version that is open and able to be integrated with PubAnnotation.

**SemRep Annotation Versions:**
  1. *Closed SemRepRDF (SemRepRDF-UMLS)*: UMLS-Only version containing UMLS licensed vocabularies.
  2. *Open SemRepRDF (SemRepRDF-Open)*: An open version of the annotations that does not include any licensed vocabularies/terminologies. To create this version, we will leverage the UMLS concepts to map to other resources that are not subject to licensing restrictions.


## Day 2: Thursday, January 11th, 2018
Today's work focused on figuring out whether or not mapping to UMLS-generated annotations is a violation of the license agreement. Specific discussions/findings on this topic are now documented on a separate Wiki page dedicated to [licensing]([[Licensing]]). We then shifted our focus to reviewing the licensing for each of the vocabularies imported by UMLS, with the goal of determining which we can keep for inclusion in the open version of the annotations. The next steps will involve choosing ontologies to use for mapping to the UMLS concept annotations. Specific discussion on this topic will also be documented on a separate Wiki page dedicated to [concept mapping]([[Concept-Mapping]]).


## Day 3: Thursday, January 12th, 2018


## Day 4: Friday, January 13th, 2018