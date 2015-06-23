This data set consists of a random set of 1000 records of distinct taxon combinations from the 18 April 2015 snapshot [ref] of the data aggregated in VertNet [ref] resolved to determine valid taxon name wherever possible using a well-defined workflow.

## Purpose
These data are meant to serve as a test set against which to compare results of taxon name resolution workflows for verbatim vertebrate names expressed in Darwin Core fields [ref].

## Contents
The data set includes an _id_ field (an integer between 1 and 1000 inclusive) to identify distinct source records. The data sets consists of the following Darwin Core Taxon fields [ref] that were used as input:

_genus_, _subgenus_, _specificEpithet_, _infraspecificEpithet_, _scientificNameAuthorship_, _scientificName_

For all records in this data set, one can introduce _kingdom_='Animalia' and _phylum_='Chordata' if these fields are required or beneficial for the process that is being tested.

The data set also include fields that were meant to be the testable outputs of the methods described below. These include:

_validCanonical_ - the canonical form (monomial, binomial, or trinomial, no authorship) of the scientific name based on the verbatim Darwin Core taxonomy fields and the external sources given in the _validSource_ and _sourceURL_ fields as of the date given in the _sourceDate_ field.

_validSource_ - the name(s) of the source(s) used to determine the name in the _validCanonical_ field. Multiple sources are separated by " | ".

_sourceURL_ - the URL(s) of the source(s) used to determine the name in the _validCanonical_ field. Multiple URLs are separated by " | ".

_sourceDate_ - the date on which the source(s) in _validSource_ and _sourceURL_ were consulted to determine the scientific name given in the _validCanonical_ field.

## Methods


## References

Darwin Core
Darwin Core Taxon fields
VertNet
VertNet snapshot 2015-04-18
