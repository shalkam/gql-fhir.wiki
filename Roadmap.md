# Implementation Status

## General
- [ ] implementing [search specs](https://www.hl7.org/fhir/search.html)

## Resources
- [x] Patient
- [x] ValueSet
- [x] Practitioner
- [x] RelatedPerson
- [x] Encounter (Still in progress)
- [ ] EpisodeOfCare
- [ ] ClinicalImpression
- [ ] Condition
- new resources will be added to the plan once the above are finished

## Structure definition parser
The structure definition parser is located [here](https://github.com/shalkam/gql-fhir/blob/master/src/data/fhir/helpers/gql-schema/index.js). it handles generating GraphQL and Mongoose schema from a structure definition json file. 
Here are the features for it waiting to be added.
- [ ] handling binding for Valuesets as defined [here](http://www.hl7.org/implement/standards/fhir/profiling.html#binding)
- [ ] adding reference type restriction for reference fields
- [ ] handling [constraints](http://www.hl7.org/implement/standards/fhir/elementdefinition-definitions.html#ElementDefinition.constraint)


