# Mimimum Information about a Marker gene sequence - Pelagic Food Webs
## Checklist: MimarksPFW

#### *Andreas Novotny*
**Stockholm University Library**

**Contact:** andreas.novotny@su.se



## About

This is a data checklist for recording necessary information needed for
publishing data  of marker gene surveys linked to marine food webs.
The checklist is based on MIxS v6.2.0 (https://w3id.org/mixs) developed by the
Genomics Standards Consortium and utilizing the MimarkS checklist with selected
vocabulary from the ""Water"" and ""Symbiont-associated"" extension packages.
This allows harmonizing with metadata formats of major sequence repositories
like the European Nucleotide Archive (https://www.ebi.ac.uk/ena/browser/home,
ENA) hosted by European Molecular Biology Laboratory (EMBL) or SRA
(https://www.ncbi.nlm.nih.gov/sra, Sequence Reac Archive) hosted by U.S.
National Centre for Biotechnology Information (NCBI).

The checklist is develop based on the needs of molecular studies of pelagic
food webs where several types of samples (both prey communities and predator-
associated gut content) is sequenced in parallel.

## Checklist description

The checklist is defined in the tab separated UTF8-encoded table `MimarksPFW_checklist.txt`. Checklist items are described with the following variables:

- `Structured comment name` name of a checklist item as it will appear in GenBank structured comments
- `Item` full name of item as it appears in the publication
- `Descriptor object` what part of the research project is being described? The checklist is organized so that data is entered in the order that it is being collected: Information about 1. Environment, 2. Sampling, 3. Prey sorting or dissection, 4. DNA extraction, 5. Library preparation, 6. Sequencing, and 7. Basic analysis, and 8. References to published raw data.
- `Definition` a description of the item, including links to ontologies and other resources that can be used to fill in values for the item.
- `Expected value` short description and/or expected value of an item.
- `Value syntax` the proper syntax for writing the value for a given item. 
- `Example` examples of values for an item.
- `Condition` weather the item is mandatory, conditional or optional
- `MIXS ID` the unique identifier of an item as a CURIE (compact URI). 'MIXS:' expands to https://w3id.org/gensc/mixs/"

This directory also contain the checklist in the file `MimarksPFW_template.xlsx` intended to be used as a data template research data.

## Values and Units

All dates, times, durations and intervals should be written in ISO 8601 formats: 

- `Dates` [YYYY]-[MM]-[DD] > 1981-04-05
- `Times` [hh]:[mm]:[ss] > 13:47:30
- `Time zones` [hh]:[mm]:[ss]Z if in UTC (coordinated universal time) > 14:45:15Z

- `Date and time` [YYYY]-[MM]-[DD]T[hh]:[mm] > 2007-04-05T14:30

- `Time intervals`  [YYYY]-[MM]-[DD]T[hh]:[mm]:[ss]TZD/[YYYY]-[MM]-[DD]T[hh]:[mm]:[ss]TZD > 2007-03-01T13:00:00Z/2008-05-11T15:30:00Z

- `Units`  Except a few cases, strict units are not defined for items in the MIGS/MIMS/MIENS checklists, wherever applicable the unit of choice should accompany the value of an item. The units should be in accordance with the The International System of Units (SI).
                        - For SI base and derived units, please see http://physics.nist.gov/cuu/Units/units.html 
                        - For SI prefixes, please see http://physics.nist.gov/cuu/Units/prefixes.html 
                        - For units outside SI, please see http://physics.nist.gov/cuu/Units/outside.html 
                        - For SI unit rules and syle conventions, please see http://physics.nist.gov/cuu/Units/checklist.html
                        
## Premissible Reporting of Missing Values

Based on: https://www.insdc.org/technical-specifications/missing-value-reporting/permissible_values

- `na` Information is inappropriate to report, can indicate that the standard itself fails to model or represent the information appropriately
- `not collected` Information of an expected format was not given because it has not been collected
- `not reported` Information of an expected format was not given, a value may be given at the later stage restricted access: Information exists but can not be released openly because of privacy concerns
- `'missing: control sample'` Information is not applicable as the sample represents a negative control sample collected in a lab.
- `'missing: sample group'` Information is not applicable as the sample represents a group of samples that do not have a single origin. E.g. for co-assembly or transcriptome assembly.
- `'missing: synthetic construct'` text: 'missing: synthetic construct' description: Information does not exist as the sample represents an ab-initio synthetic construct.
- `'missing: lab stock'` Information was not collected as the sample represents a cultured cell line or model organism under long-term lab control.
- `'missing: endangered species'` Information can not be reported as the target organism is endangered e.g. on the IUCN red-list."

## License

Creative Comons Zero v1.0 **(CC0)**

