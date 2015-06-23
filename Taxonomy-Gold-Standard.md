This data set consists of a random set of 1000 records of distinct taxon combinations from the 18 April 2015 snapshot [ref] of the data aggregated in VertNet [ref] resolved to determine valid taxon name wherever possible using a well-defined workflow.

## Purpose
These data are meant to serve as a test set against which to compare results of taxon name resolution workflows for verbatim vertebrate names expressed in Darwin Core fields [ref].

## Contents
The data set includes an id (an integer between 1 and 1000 inclusive) to identify distinct source records. The data sets consists of the following Darwin Core Taxon fields [ref] that were used as input:

genus, subgenus, specificEpithet, infraspecificEpithet, scientificNameAuthorship, scientificName

For all records in this data set, one can introduce kingdom='Animalia' and phylum='Chordata' if these fields are required or beneficial for the process that is being tested.

The data set also include fields that were meant to be the testable outputs of the methods described below. These include:

validCanonical - the canonical form (monomial, binomial, or trinomial, no authorship) of the scientific name based on the verbatim Darwin Core taxonomy fields and the external sources given in the validSource and sourceURL fields as of the date given in sourceDate.

validSource - the name(s) of the source(s) used to determine the name in the validCanonical field. Multiple sources are separated by " | ".

sourceURL - the URL(s) of the source(s) used to determine the name in the validCanonical field. Multiple URLs are separated by " | ".

sourceDate - the date on which the source(s) in validSource and sourceURL were consulted to determine the scientific name given in validCanonical.

## Methods


## References

Darwin Core
Darwin Core Taxon fields
VertNet
VertNet snapshot 2015-04-18
