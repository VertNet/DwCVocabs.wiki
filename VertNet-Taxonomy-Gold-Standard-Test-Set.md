This data set consists of a random set of 1000 records of distinct taxon combinations from the 18 April 2015 snapshot [ref] of the data aggregated in VertNet [ref] resolved to determine valid taxon name wherever possible using a well-defined workflow.

## Purpose
These data are meant to serve as a test set against which to compare results of taxon name resolution workflows for verbatim vertebrate names expressed in Darwin Core fields [ref].

## Contents
The data set includes an **_id_** field (an integer between 1 and 1000 inclusive) to identify distinct source records. The data sets consists of the following Darwin Core Taxon fields [ref] that were used as input:

**_genus_**, **_subgenus_**, **_specificEpithet_**, **_infraspecificEpithet_**, **_scientificNameAuthorship_**, **_scientificName_**

For all records in this data set, one can introduce _kingdom_ = 'Animalia' and _phylum_ = 'Chordata' if these fields are required or beneficial for the process that is being tested.

The data set also includes fields that were meant to be the testable outputs of the methods described below. These include:

**_validCanonical_** - the canonical form (monomial, binomial, or trinomial, no authorship) of the scientific name based on the verbatim Darwin Core taxonomy fields and the external sources given in the _validSource_ and _sourceURL_ fields as of the date given in the _sourceDate_ field.

**_validSource_** - the name(s) of the source(s) used to determine the name in the _validCanonical_ field. Multiple sources are separated by " | ".

**_sourceURL_** - the URL(s) of the source(s) used to determine the name in the _validCanonical_ field. Multiple URLs are separated by " | ".

**_sourceDate_** - the date on which the source(s) in _validSource_ and _sourceURL_ were consulted to determine the scientific name given in the _validCanonical_ field.

Finally, the data set includes fields that show detactable characteristics of the taxon data in the record. All fields for which the name begins with 'con-' refer to characteristics of a name constructed from a concatenation of the atomized scientific name fields (_genus_, _subgenus_, _specificEpithet_, _infraspecificEpithet_, _scientificNameAuthorship_), called the "**_constructedscientificname_**". All fields for which the name begins with 'sn-' refer to a special combination of the _scientificName_ field with the _infraspecificEpithet_, called the "**_scientificnameplus_**" (see Methods for a description of this combination). 

**_con-ms_** - there is some misspelling in the _constructedscientificname_. If TRUE, this constitutes an error.
 
**_con-sp_** - there is a species _identificationQualifier_ [ref] in the _constructedscientificname_. If TRUE, this constitutes an error.

**_con-inf_** - there is an infraspecific _identificationQualifier_ [ref] in the _constructedscientificname_. If TRUE, this constitutes an error.

**_con-ws_** - there is extra whitespace (space, tab, non-printing character) in the _constructedscientificname_. If TRUE, this constitutes an error.
 
**_con-cap_** -  there is incorrect capitalization in the _constructedscientificname_. If TRUE, this constitutes an error.

**_con-sg_** - there is a subgenus in the _constructedscientificname_. If TRUE, this does not necessarily constitute and error.

**_con-rnk_** - there is name from an incorrect taxon rank in the _constructedscientificname_. Because the _constructedscientificname_ is composed of the _genus_, _subgenus_, _specificEpithet_, _infraspecificEpithet_, and _scientificNameAuthorship_, is not appropriate to have names for other ranks (such as family) in the _constructedscientificname_, even if it is appropriate to have names of other ranks in the _scientificName_ according to the Darwin Core definition [ref] of that term. If con-rnk is TRUE, this constitutes an error.

**_con-auth_** - there is a _scientificNameAuthorship_ string in the _constructedscientificname_. Note: this might occur even if the _scientificNameAuthorship_ field is empty, if one of the other fields constituting the _constructedscientificname_ contains an author string. If TRUE, this does not necessarily constitute and error.

**_con-authcap_** - there is incorrect capitalization in the _scientificNameAuthorship_ string in the _constructedscientificname_. If TRUE, this constitutes an error.

**_con-hyb_** - there is a hybrid formula in the _constructedscientificname_. If TRUE, this constitutes an error.

**_con-cf_** - there is a 'cf' _identificationQualifier_ [ref] in the _constructedscientificname_.

**_con-qu_** - there is a question mark _identificationQualifier_ [ref] in the _constructedscientificname_.

**_con-ab_** - there is an inappropriate abbreviation of a taxon name in the _constructedscientificname_. Note: Abbreviations in _scientificNameAuthorship_ may be appropriate.

**_con-ex_** - there is something extra in the _constructedscientificname_ (distinct from the other errors captured in other con- fields).

**_con-enc_** - there is an character encoding issue in the _constructedscientificname_. Note: this can happen when the data have passed through an incorrect coding at some point in their history, for example, when UTF8-encoded data have been opened in Excel and then saved again, without importing the original as UTF8.

**_con-valid_** - a statement about the validity of the _constructedscientificname_. One of “valid”, “invalid” or “not applicable”, where "not applicable" applies if _constructedscientificname_ is empty or consists of only a _scientificNameAuthorship_.

**_con-rank_** - the most specific taxon rank in the _constructedscientificname_.
<hr>
**_sn-ms_** - there is some misspelling in the _scientificnameplus_. If TRUE, this constitutes an error.
 
**_sn-sp_** - there is a species _identificationQualifier_ [ref] in the _scientificnameplus_. If TRUE, this constitutes an error.

**_sn-inf_** - there is an infraspecific _identificationQualifier_ [ref] in the _scientificnameplus_. If TRUE, this constitutes an error.

**_sn-inf-missing_** - the _infraspecificEpithet_ field is not empty and the record has a _scientificName_ that does not include an infraspecific epithet. If TRUE, this constitutes an error.

**_sn-ws_** - there is extra whitespace (space, tab, non-printing character) in the _scientificnameplus_. If TRUE, this constitutes an error.
 
**_sn-cap_** -  there is incorrect capitalization in the _scientificnameplus_. If TRUE, this constitutes an error.

**_sn-sg_** - there is a subgenus in the _scientificnameplus_. If TRUE, this does not necessarily constitute and error.

**_sn-auth_** - there is a _scientificNameAuthorship_ string in the _scientificnameplus_. If TRUE, this does not necessarily constitute and error.

**_sn-authcap_** - there is incorrect capitalization in the _scientificNameAuthorship_ part of the _scientificnameplus_. If TRUE, this constitutes an error.

**_sn-hyb_** - there is a hybrid formula in the _scientificnameplus_. If TRUE, this constitutes an error.

**_sn-cf_** - there is a 'cf' _identificationQualifier_ [ref] in the _scientificnameplus_.

**_sn-qu_** - there is a question mark _identificationQualifier_ [ref] in the _scientificnameplus_.

**_sn-ab_** - there is an inappropriate abbreviation of a taxon name in the _scientificnameplus_. Note: Abbreviations in _scientificNameAuthorship_ may be appropriate.

**_sn-ex_** - there is something extra in the _scientificnameplus_(distinct from the other errors captured in other sn- fields).

**_sn-enc_** - there is an character encoding issue in the _scientificnameplus_. Note: this can happen when the data have passed through an incorrect coding at some point in their history, for example, when UTF8-encoded data have been opened in Excel and then saved again, without importing the original as UTF8.

**_sn-valid_** - a statement about the validity of the _scientificnameplus_. One of “valid”, “invalid” or “not applicable”, where "not applicable" applies if _scientificnameplus_ is empty or consists of only a _scientificNameAuthorship_.

**_sn-rank_** - the most specific taxon rank in the _scientificnameplus_.

**_dwcsn-rank_** - the most specific taxon rank in the _scientificName_ (not _scientificnameplus_).

## Methods
The input for this data set was derived from the complete set of 17,412,547 published occurrence records integrated in the VertNet network as of 18 April 2015 as well as from primary unpublished sources as explained below. This snapshot of VertNet [ref] was uploaded into a Google BigQuery table (vertnet_latest) for easy filtering and extraction of subsets.

VertNet is comprised of data aggregated from self-published sources as well as sources published with the help of and hosted by VertNet. Vertebrate data published via the VertNet IPT [ref] have been passed through customized "migrators" based on the VertNet toolkit [ref], while self-hosted sources have not. These migrators provide standardized scientific names and classifications in the Darwin Core taxon fields and preserve the verbatim classification from the source in the Darwin Core higherClassification field. Thus, any study of the raw, unadulterated, verbatim taxonomic content of VertNet must use the pre-migration data for those data sets that are hosted by VertNet. 

constructedscientificname, scientificnameplus

### Self-hosted data sets

### VertNet hosted data sets 

## Contribute

## References

Darwin Core. http://rs.tdwg.org/dwc/

Darwin Core Taxon fields. http://rs.tdwg.org/dwc/terms/#taxonindex

identificationQualifier. http://rs.tdwg.org/dwc/terms/#identificationQualifier

scientificName. http://rs.tdwg.org/dwc/terms/#scientificName

VertNet. http://vertnet.org

VertNet IPT. http://ipt.vertnet.org

VertNet snapshot 2015-04-18. KNB citation

VertNet toolkit. https://github.com/VertNet/toolkit