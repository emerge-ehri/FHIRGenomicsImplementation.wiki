## IG Package
### IG URL
http://build.fhir.org/ig/HL7/genomics-reporting
### IG Package URL
http://build.fhir.org/ig/HL7/genomics-reporting/package.tgz

## Upload Definition to HAPI server 
hapi-fhir-cli upload-definitions -t http://localhost:8080/hapi-fhir-jpaserver/fhir/ -v r4

## Enable Terminology uploader on HAPI-FHIR JPA Server
In the class ca.uhn.fhir.jpa.starter.JpaRestfulServer, update code as below:

if (true) { 
   registerProvider(appCtx.getBean(TerminologyUploaderProvider.class));
}

## HAPI FHIR CLI Upload Terminology
### LOINC
hapi-fhir-cli upload-terminology -v r4 -t http://localhost:8080/hapi-fhir-jpaserver/fhir/ -u http://loinc.org -d /Users/sl9/src/hapi-fhir-resources/Loinc_2.66.zip -d /Users/sl9/src/hapi-fhir-resources/loincupload.properties

http://localhost:8080/hapi-fhir-jpaserver/fhir/CodeSystem/$lookup?system=http://loinc.org&code=81247-9

### SNOMED
hapi-fhir-cli upload-terminology -v r4 -t http://localhost:8080/hapi-fhir-jpaserver/fhir/ -u http://snomed.info/sct -d /Users/sl9/src/hapi-fhir-resources/SnomedCT_USEditionRF2_PRODUCTION_20190301T120000Z.zip

http://localhost:8080/hapi-fhir-jpaserver/fhir/CodeSystem/$lookup?system=http://snomed.info/sct&code=5699003

The zip file and property file directories need to be the full path

## Upload file (Profile) to FHIR server
curl http://localhost:8080/hapi-fhir-jpaserver/fhir/StructureDefinition/us-core-race --upload-file StructureDefinition-us-core-race.json

## Add Conformance Statement to FHIR server. 
More info about Capability Statement <a href='https://hl7.org/fhir/R4/conformance-rules.html'>here</a> 

## Add Capability Statement to FHIR server. (Should be part of conformance?)
More info about Capability Statement <a href='https://hl7.org/fhir/R4/capabilitystatement-definitions.html'>here</a> 