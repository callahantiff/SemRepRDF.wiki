# Mapping Open Resources to UMLS Concepts
The goal of mapping the annotations to ontologies is to extend the expressivity and richness of the SemRep annotations. An example is shown in Figure 1 below. The gray nodes connected by the *inhibits, treats,* and *ISA* edges illustrate three annotations provided by SemRep. All other nodes and edges are those that will be added to as a result of this project. 

![](https://github.com/callahantiff/SemRepRDF/blob/master/images/SemRepRDF_Open.jpg)
Figure 1.  Mapping open resources and ontology identifiers to SemRep concept and relation annotations

The table below illustrates the mappings we intend to make between the UMLS resources we are including and ontologies. The second half of the table is specifically focused on the mappings between Semantic Network relations and ontologies. [Information source](https://docs.google.com/spreadsheets/d/1e0vx7WoTJa4HQ02jx_95kf-gC9b68X8P0hg02M3KAek/edit#gid=1572020146). Please note that the mappings from the Semantic Network Relations to the OBO ontologies is still in progress.
 
<table>
  <tr>
   <td><b>Source</b></td>
   <td><b>Mapping</b></td>
   <td><b>Notes</b></td>
  </tr>
  <tr>
   <td colspan="5"><b>CONCEPT ANNOTATIONS</b></td>
  </tr>
 
   <tr>
    <td> Anatomical Therapeutic Chemical (ATC)</td>
    <td> ChEBI,<br>GO,<br>UBERON</td>
    <td> Using concept identifiers as well as creating mappings to external concept identifiers</td>
  </tr>
  
   <tr>
   <td> DrugBank</td>
   <td> ChEBI</td>
   <td> Internally using concept identifiers to map to external identifiers</td>
 </tr>
 
 <tr>
  <td> Gene Ontology (GO)</td>
  <td> Sources included in dbxref mappings</td>
  <td> Using concept identifiers</td>
</tr>

<tr>
 <td> HUGO Gene Nomenclature Committee (HGNC)</td>
 <td> Ensembl</td>
 <td> Using concept identifiers as well as creating mappings to external concept identifiers</td>
</tr>

<tr>
 <td> Human Phenotype Ontology (HPO)</td>
 <td> Sources included in dbxref mappings</td>
 <td> Using concept identifiers</td>
</tr>

<tr>
 <td> The International Classification of Diseases, Ninth Revision, Clinical Modification (ICD9-CM)</td>
 <td> DOID,<br>HPO</td>
 <td> Internally mapping to external concept identifiers</td>
</tr>

<tr>
 <td> The International Classification of Diseases, Tenth Revision (ICD10)</td>
 <td> ATC,<br>ChEBI</td>
 <td> Internally mapping to external concept identifiers. Will use mappings from the Jensen Lab</td>
</tr>

<tr>
 <td> The International Classification of Diseases, Tenth Revision, Procedure Coding System (ICD10-PCS)</td>
 <td> LOINC</td>
 <td> Internally mapping to external concept identifiers</td>
</tr>

<tr>
 <td> The Logical Observation Identifiers Names and Codes terminology (LOINC)</td>
 <td> ATC,<br>ChEBI,<br>CL,<br>CSSO,<br>DOID,<br>DRON,<br>DINTO,<br>GO,<br>HPO,<br>SYMP,<br>UBERON</td>
 <td> Using concept identifiers as well as creating mappings to external concept identifiers</td>
</tr>

<tr>
 <td> NCBI Taxonomy</td>
 <td> Sources included in dbxref mappings</td>
 <td> Using concept identifiers</td>
</tr>

<tr>
 <td> National Drug File - Reference Terminology</td>
 <td> ATC,<br>ChEBI</td>
 <td> Internally mapping concept identifiers to external concept identifiers</td>
</tr>

<tr>
 <td> Foundational Model of Anatomy (FMA)</td>
 <td> UBERON</td>
 <td> Internally mapping to external concept identifiers</td>
</tr>

<tr>
 <td> The Healthcare Common Procedure Coding System (HCPCS)</td>
 <td> LOINC</td>
 <td> Internally mapping to external concept identifiers</td>
</tr>

<tr>
 <td> Online Mendelian Inheritance in Man (OMIM)</td>
 <td> DOID,<br>HPO</td>
 <td> Internally mapping concept identifiers to external concept identifiers</td>
</tr>

 <tr>
 <td colspan="5"><b>RELATION ANNOTATIONS (n= 68)</b></td>
 </tr>

<tr>
 <td> ISA</td>
 <td>rdfs:subClassOf </td>
 <td>Confident mapping</td>
</tr>

<tr>
 <td> PART_OF</td>
 <td>obo:BFO_0000050 </td>
 <td>Confident mapping to <i>part of</i></td>
</tr>

<tr>
 <td> PROCESS_OF</td>
 <td>obo:BFO_0000066</td>
 <td>Confident mapping to <i>occurs in</i></td>
</tr>

<tr>
 <td> TREATS</td>
 <td>obo:RO_0002606;<br>
obo:RO_0002599
 </td>
 <td>Confident mappings, but mappings must be made according to subject and object concept types. 
<ui>
<li>If subject is a chemical, then use <i>is substance that treats</i>. </li>
<li>If subject is a procedure, then use <i>capable of inhibiting or preventing pathological process</i></li>
</ui>
</td>
</tr>

<tr>
 <td> LOCATION_OF</td>
 <td>obo:RO_0001015;<br>
obo:BFO_0000067
 </td>
 <td>Confident mappings, but mappings must be made according to subject and object concept types. 
<ui>
<li>If subjects and objects are continuants, then use <i>location of</i>. </li>
<li>If subject is a continuant and object is a occurrent, then use <i>contains process</i></li>
</ui>
</td>
</tr>

<tr>
 <td> INTERACTS_WITH</td>
 <td>obo:RO_0002434</td>
 <td>Confident mapping to <i>interacts with</i></td>
</tr>

<tr>
 <td> PRECEDES</td>
 <td>obo:BFO_0000063</td>
 <td>Confident mapping to <i>precedes</i></td>
</tr>

<tr>
 <td> PREP</td>
 <td>NONE</td>
 <td>Not including this relation (n= 6 predications)</td>
</tr>

<tr>
 <td> SPEC</td>
 <td>NONE</td>
 <td>Not including this relation (n= 1 predications)</td>
</tr>

<tr>
 <td> NOM</td>
 <td>NONE</td>
 <td>Not including this relation (n= 2 predications)</td>
</tr>

<tr>
 <td> 258</td>
 <td>NONE</td>
 <td>Not including this relation (n= 1 predications)</td>
</tr>

<tr>
 <td> 394</td>
 <td>NONE</td>
 <td>Not including this relation (n= 1 predications)</td>
</tr>

<tr>
 <td> 240</td>
 <td>NONE</td>
 <td>Not including this relation (n= 1 predications)</td>
</tr>

<tr>
 <td> 1176</td>
 <td>NONE</td>
 <td>Not including this relation (n= 2 predications)</td>
</tr>





</table> 

**Acronyms:**<br>
  * Anatomical Therapeutic Chemical (ATC);<br>
  * Cell Ontology (CL);<br>
  * Chemical Entities of Biological Interest (ChEBI);<br>
  * Clinical Signs and Symptoms Ontology (CSSO);<br>
  * Human Disease Ontology (DOID);<br>
  * Drug Ontology (DRON);<br>
  * Drug-Drug Interactions Ontology (DINTO);<br>
  * Gene Ontology (GO);<br>
  * Human Phenotype Ontology (HPO);<br>
  * Logical Observation Identifiers Names and Codes terminology (LOINC);<br>
  * Symptom Ontology (SYMP);<br>
  * Uber Anatomy Ontology (UBERON)
