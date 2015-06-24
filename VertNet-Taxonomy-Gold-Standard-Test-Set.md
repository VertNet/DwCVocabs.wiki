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

Finally, the data set includes fields that show detactable characteristics of the taxon data in the record. All fields for which the name begins with 'con-' refer to characteristics of a name constructed from a concatenation of the atomized scientific name fields (_genus_, _subgenus_, _specificEpithet_, _infraspecificEpithet_, _scientificNameAuthorship_), called the "constructed scientific name". All fields for which the name begins with 'sn-' refer to a special combination of the _scientificName_ field with the _infraspecificEpithet_, called the "scientific name plus" (see Methods for a description of this combination). 

**__** - 
**__** - 
**__** - 
**__** - 
**__** - 
**__** - 
**__** - 
**__** - 
**__** - 

## Methods
The input for this data set was derived from the complete set of 17,412,547 published occurrence records integrated in the VertNet network as of 18 April 2015 as well as from primary unpublished sources as explained below. This snapshot of VertNet [ref] was uploaded into a Google BigQuery table (vertnet_latest) for easy filtering and extraction of subsets.

VertNet is comprised of data aggregated from self-published sources as well as sources published with the help of and hosted by VertNet. Vertebrate data published via the VertNet IPT [ref] have been passed through customized "migrators" based on the VertNet toolkit [ref], while self-hosted sources have not. These migrators provide standardized scientific names and classifications in the Darwin Core taxon fields and preserve the verbatim classification from the source in the Darwin Core higherClassification field. Thus, any study of the raw, unadulterated, verbatim taxonomic content of VertNet must use the pre-migration data for those data sets that are hosted by VertNet. 

constructedscientificname, scientificnameplus

### Self-hosted data sets

### VertNet hosted data sets 

## References

Darwin Core. http://rs.tdwg.org/dwc/

Darwin Core Taxon fields. http://rs.tdwg.org/dwc/terms/#taxonindex

VertNet. http://vertnet.org

VertNet IPT. http://ipt.vertnet.org

VertNet snapshot 2015-04-18. KNB citation

VertNet toolkit. https://github.com/VertNet/toolkit