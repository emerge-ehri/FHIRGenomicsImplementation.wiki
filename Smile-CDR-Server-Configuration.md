## Install Smile CDR
tar -xf smilecdr-2020.02.PRE-[version].tar.gz

Setup DB info in: /classes/cdr-config-Master.properties

## Upload Definition to Smile CDR
./bin/smilecdr status/start/stop

./smileutil upload-definitions -t http://localhost:8000 -v r4 -b [username]:[password]

## Upload Terminology to Smile CDR
### LOINC
./smileutil upload-terminology -d /home/.../Loinc_2.67.zip -d /home/.../loincupload.properties -v r4 -t http://localhost:8000 -u http://loinc.org -b [username]:[password]

http://localhost:8000/CodeSystem/$lookup?system=http://loinc.org&code=81247-9
### SNOMED
./smileutil upload-terminology -d /home/.../SnomedCT_USEditionRF2_PRODUCTION_20190901T120000Z.zip -v r4 -t http://localhost:8000 -u http://snomed.info/sct -b [username]:[password]

http://localhost:8000/CodeSystem/$lookup?system=http://snomed.info/sct&code=5699003

The zip file and property file directories need to be full path.

## Upload Profile to Smile CDR
In the Fhirweb UI, go to StructureDefinition -> CRUD operations -> copy each StructureDefinition-*.json text to the Create textbox -> click Create button

## Security Config
Admin_web UI -> Module Configuration: fhir_endpoint 8000 -> Auth: General for APIs -> set Allow Anonymous Access as No

Admin_web UI -> Module Configuration: fhir_endpoint 8000 -> Auth: HTTP Basic -> set HTTP Basic Security as Yes