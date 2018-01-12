## UMLS Licensing
The [UMLS license agreement](https://uts.nlm.nih.gov/license.html) has two points that are particularly relevant for creating an open source version of the SemRep annotations:
  * Point 3 - LICENSEE is prohibited from distributing the UMLS Metathesaurus or subsets of it, including individual vocabulary sources within the Metathesaurus, except (a) as an integral part of computer applications developed by LICENSEE for a purpose other than redistribution of vocabulary sources contained in the UMLS Metathesaurus and (b) if permitted by paragraph 12 of this agreement
    * *SOLUTION:* To ensure that we are not violating any of the license agreements for the vocabularies included in the UMLS, we investigated each vocabulary's license and Terms of Use. From the original list of vocabularies, we selected 15 to include, of which we plan to use the proprietary identifiers only for mapping to open ontologies/terminolgies (see Table below for details). Please see the [full list of annotated vocabularies](https://docs.google.com/spreadsheets/d/1e0vx7WoTJa4HQ02jx_95kf-gC9b68X8P0hg02M3KAek/edit#gid=0) for additional details.
  * Point 4 - LICENSEE agrees to inform NLM prior to distributing any application(s) in which it is using the UMLS Metathesaurus and is encouraged to inform NLM of any difficulties encountered in using the UMLS Metathesaurus, and changes or enhancements to the UMLS Metathesaurus that would make it more useful to LICENSEE and its user groups.
    * *SOLUTION:* We will email Olivier Bodenreider or another NLM contact, to inform them of our plans. Within that email, we will provide a link to this Wiki as a means of providing transparent documentation regarding our decision making process.

### Modified Plan Given Licensing Restrictions
To ensure that we are not violating any of the Terms and Conditions specified in the [UMLS License](https://uts.nlm.nih.gov/license.html), we have decided to generate two versions of the SemRepRDF annotations:
  1. The SemRep representation uses concepts that are part of the UMLS Metathesaurus and are thus subject to the [UMLS license agreement](https://uts.nlm.nih.gov/license.html).
  2. The open SemRepRDF version has been generated in such a way that all annotated concept identifiers come only from terminologies, vocabularies, and ontologies with open license agreements. <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/80x15.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>. Minor modifications to the original SemRep predications include the mapping of UMLS CUIs to open resource concept identifiers. To ensure that we are not in violation of the UMLS license and are complying with the Semantic Knowledge Representation [Terms and of Use](https://skr3.nlm.nih.gov/TermsAndCond.html), we will do the following:
      * Internally map all CUIs to open resource concept identifiers, thus removing any mappings to UMLS Thesaurus vocabularies that have copyright constraints. The specific resources used, including details regarding their mapping can be found on the [[Resource Mapping]] Wiki sub-page.


 ### SemRepRDF-Open Resources and Tools
 
 Table of UMLS Metathesaurus vocabularies and NLM tools used when generating SemRepRDF-Open.  
  
<table>
  <tr>
   <td><b>Source</b></td>
   <td><b>Version</b></td>
   <td><b>License</b></td>
   <td><b>Terms of Use</b></td>
   <td><b>Useage</b></td>
  </tr>
  <tr>
   <td colspan="5"><b>RESOUCES</b></td>
  </tr>
 
   <tr>
    <td> Anatomical Therapeutic Chemical (ATC)</td>
    <td> 2017AB</td>
    <td> Non-Commercial</td>
    <td> Use of all or parts of the material requires reference to the WHO Collaborating Centre for Drug Statistics Methodology. Copying and distribution for commercial purposes is not allowed. <a href="https://www.whocc.no/copyright_disclaimer/">Additional Information</a>. Changing or manipulating the material is not allowed.</td>
    <td> Using concept identifiers and mapping identifiers to ChEBI, GO, UBERON</td>
  </tr>
  
   <tr>
   <td> DrugBank</td>
   <td> 2017AB</td>
   <td> CC BY-NC 4.0</td>
   <td> DrugBank is offered to the public as a freely available resource. Use and re-distribution of the data, in whole or in part, for commercial purposes (including internal use) requires a license. <a href="https://www.drugbank.ca/about"> Additional Information</a></td>
   <td> Internally using concept identifiers to map to ChEBI identifiers</td>
 </tr>
 
 <tr>
  <td> Gene Ontology (GO)</td>
  <td> 2017AB</td>
  <td> CC-BY 4.0</td>
  <td> The GOC wishes the users and consumers of GO data publicly display the date(s) and/or version number(s) of the relevant GO files, data, or software version. The GO is evolving and changes regularly--this information is critical to downstream consumers and users. <a href="http://www.geneontology.org/page/use-and-license"> Additional Information</a></td>
  <td> Using concept identifiers</td>
</tr>

<tr>
 <td> HUGO Gene Nomenclature Committee (HGNC)</td>
 <td> 2017AB</td>
 <td> It is a condition of our funding from NIH and the Wellcome Trust that the nomenclature and information we provide is freely available to all.</td>
 <td> Anyone may use the HGNC data, but we request that they reference the "HUGO Gene Nomenclature Committee at the European Bioinformatics Institute" and the website where possible. <a href="https://www.genenames.org/about/overview"> Additional Information</a></td>
 <td> Using concept identifiers as well as creating mappings to Ensembl</td>
</tr>

<tr>
 <td> Human Phenotype Ontology (HPO)</td>
 <td> 2017AB</td>
 <td> The HPO vocabularies, annotation files, tools and documentation are freely available.</td>
 <td> The HPO is copyrighted to protect the integrity of the vocabularies, which means that changes to the HPO vocabularies need to be done by HPO developers. However, anyone can download the HPO and use the ontologies or other HPO files under three conditions:
<ul>
<li>That the Human Phenotype Ontology Consortium is acknowledged and cited properly.</li>
<li>That any HPO Consortium file(s) displayed publicly include the date(s) and/or version number(s) of the relevant HPO file(s).</li>
<li>That neither the content of the HPO file(s) nor the logical relationships embedded within the HPO file(s) be altered in any way. (Content additions and modifications have to be suggested using our issue tracker).</li>
<li>We suggest that you follow standard scientific citation practice if you use the HPO in publications.<br>5)Services and products have to display a short acknowledgement statement, that makes clear that the service/product is using HPO.</li>
</ul>
<a href="http://human-phenotype-ontology.github.io/license.html"> Additional Information</a></td>
 <td> Using concept identifiers</td>
</tr>

<tr>
 <td> The International Classification of Diseases, Ninth Revision, Clinical Modification (ICD9-CM)</td>
 <td> 2017AB</td>
 <td> Not specified in readme when downloaded</td>
 <td> Availible for download via ftp through the CDC. <a href="https://www.cms.gov/Medicare/Coding/ICD9ProviderDiagnosticCodes/codes.html"> Additional Information</a></td>
 <td> Internally mapping concept identifiers to HPO and DOID</td>
</tr>

<tr>
 <td> The International Classification of Diseases, Tenth Revision (ICD10)</td>
 <td> 2017AB</td>
 <td> WHO is able to issue internal licences to organizations wishing to incorporate WHO
classifications into their internal information systems for use by employees for use for
administrative purposes eg. health records management". </td>
 <td> For more information regarding guidelines for using resource, see link. <a href="http://www.who.int/about/licensing/Internettext_FAQ.pdf"> Additional Information</a></td>
 <td> Internally mapping concept identifiers to ATC and ChEBI</td>
</tr>

<tr>
 <td> The International Classification of Diseases, Tenth Revision, Procedure Coding System (ICD10-PCS)</td>
 <td> 2017AB</td>
 <td> WHO is able to issue internal licences to organizations wishing to incorporate WHO
classifications into their internal information systems for use by employees for use for
administrative purposes eg. health records management.</td>
 <td> For more information regarding guidelines for using resource, see link. <a href="http://www.who.int/about/licensing/Internettext_FAQ.pdf"> Additional Information</a></td>
 <td> Internally mapping concept identifiers to LOINC</td>
</tr>

<tr>
 <td> The Logical Observation Identifiers Names and Codes terminology (LOINC)</td>
 <td> 2017AB</td>
 <td> Licensed and Copyrighted, free to use</td>
 <td> The Terms of Use are very detailed, see link. <a href="https://loinc.org/license/"> Additional Information</a></td>
 <td> Using concept identifiers as well as creating mappings to ATC, ChEBI, CL, CSSO, GO, HPO, DOID, SYMP, DRON, DINTO, UBERON</td>
</tr>

<tr>
 <td> NCBI Taxonomy</td>
 <td> 2017AB</td>
 <td> Databases of molecular data on the NCBI Web site include such examples as nucleotide sequences (GenBank), protein sequences, macromolecular structures, molecular variation, gene expression, and mapping data. They are designed to provide and encourage access within the scientific community to sources of current and comprehensive information. Therefore, NCBI itself places no restrictions on the use or distribution of the data contained therein. Nor do we accept data when the submitter has requested restrictions on reuse or redistribution. </td>
 <td> For more information regarding guidelines for using resource, see link. <a href="https://www.ncbi.nlm.nih.gov/home/about/policies/"> Additional Information</a></td>
 <td> Using concept identifiers as well as creating mappings to ATC, ChEBI, CL, CSSO, GO, HPO, DOID, SYMP, DRON, DINTO, UBERON</td>
</tr>

<tr>
 <td> National Drug File - Reference Terminology</td>
 <td> 2017AB</td>
 <td> UMLS Category 0 license; but vocabulary can be downloaded from NCI without license or registration. </td>
 <td> For more information regarding guidelines for using resource, see link. <a href="https://evs.nci.nih.gov/ftp1/NDF-RT/"> Additional Information</a></td>
 <td> Internally mapping concept identifiers to ATC and ChEBI</td>
</tr>

<tr>
 <td> Foundational Model of Anatomy (FMA)</td>
 <td> 2017AB</td>
 <td> Licensed through the University of Washington, which states "The Foundational Model of Anatomy ontology (FMA) is OPEN SOURCE and available for general use". </td>
 <td> For more information regarding guidelines for using resource, see link. <a href="http://sig.biostr.washington.edu/projects/fm/AboutFM.html"> Additional Information</a></td>
 <td> Internally mapping concept identifiers to ATC and ChEBI</td>
</tr>

<tr>
 <td> The Healthcare Common Procedure Coding System (HCPCS)</td>
 <td> 2017AB</td>
 <td> Subject to same licensing as Current Procedural Terminology (CPT) codes. The AMA licenses thousands of organizations to use CPT data in a broad array of applications. The AMA’s licensing model for CPT is based on individual users. In each of these cases, organizations that utilize CPT in one of these systems are required to obtain a license for each system and for each Individual user—regardless of the number of codes they use. </td>
 <td> For more information regarding guidelines for using resource, see link. <a href="https://www.ama-assn.org/practice-management/cpt-licensing-health-care-delivery-organizations"> Additional Information</a></td>
 <td> Internally mapping concept identifiers to LOINC</td>
</tr>

<tr>
 <td> Online Mendelian Inheritance in Man (OMIM)</td>
 <td> 2017AB</td>
 <td> License prevents redistribution. </td>
 <td> For more information regarding guidelines for using resource, see link. <a href="https://www.omim.org/help/agreement"> Additional Information</a></td>
 <td> Internally mapping concept identifiers to DOID and HPO</td>
</tr>

 <tr>
 <td colspan="5"><b>TOOLS</b></td>
 </tr>

<tr>
 <td> Semantic Knowledge Representation</td>
 <td> 2017AB - Version 1.7</td>
 <td> SKR resources are available to all applicants at no charge, both within and outside the United States. </td>
 <td> Redistributions of SKR resources in source or binary form must include the following list of conditions in the documentation and other materials provided with the distribution.
 <ul>
<li>In any publication or distribution of all or any portion of the SKR resources: (1) the user must attribute the source of the tools as SemRep and SemRep Tools with the release number and date; (2) the user must clearly annotate within the source code any modification made to SemRep and SemRep Tools; and (3) any subsequent distribution of the program, tools, or material based on SemRep and SemRep Tools, must be accomplished within the context of an open source set of terms and conditions such as the GNU General License.</li>
<li>Bugs, questions, and/or issues relating to an SKR resource should be directed to the most recent in the chain of entities that may have modified and re-distributed this code.</li>
<li>Users shall not assert any proprietary rights to any portion of an SKR resource, nor represent it or any part thereof to anyone as other than a United States Government product.</li>
<li>The name of the U.S. Department of Health and Human Services, National Institutes of Health, National Library of Medicine, and Lister Hill National Center for Biomedical Communications may not be used to endorse or promote any products derived from an SKR resource without specific prior written permission.</li>
<li>Neither the United States Government, the U.S. Department of Health and Human Services, the National Institutes of Health, the National Library of Medicine, the Lister Hill National Center for Biomedical Communications, nor any of their agencies, contractors, subcontractors, or employees make any warranties, expressed or implied, with respect to the SKR resources, and furthermore, they assume no liability for any party's use, or the results of such use, of any part of these tools.</li>
<li>These Terms and Conditions are in effect as long as the user retains any part of the SKR resources.</li>
</ul>
<a href="https://skr3.nlm.nih.gov/TermsAndCond.html"> Additional Information</a></td>
 <td> Not applicable</td>
</tr>

<tr>
 <td> Semantic Network</td>
 <td> 2017AB - Version 54</td>
 <td> The following Terms and Conditions apply for use of the UMLS Semantic Network. Using the UMLS Semantic Network indicates your acceptance of the following Terms and Conditions. These Terms and Conditions apply to all the UMLS Semantic Network files, independent of format and method of acquisition. </td>
 <td> For more information regarding guidelines for using resource, see link. <a href="https://semanticnetwork.nlm.nih.gov/TermsAndConditions.html"> Additional Information</a></td>
 <td> Not applicable</td>
</tr>


</table>  