# Implementation Status
- [x] Patient
- [x] ValueSet
- [x] Practitioner
- [x] RelatedPerson
- [x] Encounter (Still in progress)
- [ ] EpisodeOfCare
- [ ] ClinicalImpression
- [ ] Condition
- new resources will be added to the plan once the above are finished

# Technical 
- [ ] Figure out how to link a [code](http://www.hl7.org/fhir/datatypes.html#code)  - whether as a stand-alone field or inside [Coding](http://www.hl7.org/fhir/datatypes.html#Coding) or [CodeableConcept](http://www.hl7.org/fhir/datatypes.html#CodeableConcept) Element - to the corresponding [ValueSet](http://www.hl7.org/fhir/valueset.html) to return an ENUM field for example.
- [ ] Figure out how to handle [references](http://www.hl7.org/fhir/references.html#Reference) and add reference type restriction as defined in FHIR
- Please let me know if there is something going the wrong way in my implementation, Any help guidance will be appreciated

