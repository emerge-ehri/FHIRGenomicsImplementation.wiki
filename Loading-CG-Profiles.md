Jamie Jones: That looks like it would have all the definitions, yes. We also included a 'downloads' tab on the IG, which (for the published stu 1.0 version) is available here http://hl7.org/fhir/uv/genomics-reporting/downloads.html

Just the artifact definitions should be all you need to add to a server, let us know if you run into any difficulty--some implementations throw errors on a few of our profiles as the "narrative" section of the structureDefinition is very large.

Jamie Jones: you can also use the java validator as we describe it on http://hl7.org/fhir/uv/genomics-reporting/index.html#understanding-fhir