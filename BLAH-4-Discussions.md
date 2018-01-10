# BLAH Discussions

## Day 1: Wednesday, January 10th, 2018
After presenting the proposed work I engaged in discussion with Lars Juhl-Jensen regarding UMLS licensing. Specifically, we discussed different options for converting the SemRep annotations into a resource that could be open for public download without violating the UMLS license agreement. From this discussion, I have decided to generate two different versions of annotations (see details below). This approach is favorable in that it allows me to complete the project I initially proposed, resulting in the generation of a linked resource in compliance with UMLS licensing as well as developed a version that is open and able to be integrated with PubAnnotation.

**SemRep Annotation Versions:**
  1. *Closed SemRepRDF*: UMLS-Only version containing UMLS licensed vocabularies.
  2. *Open SemRepRDF*: An open version of the annotations that does not include any licensed vocabularies/terminologies. To create this version, we will leverage the UMLS concepts to map to other resources that are not subject to licensing restrictions. To do this I will utilize several different approaches:  

**Sources Mapped to UMLS to Generate Open SemRepRDF:**
  * [UBERON](http://uberon.github.io/) - UBERON dbXref