# freebird.semantic-integration-extensions.f-05-01

SM Cubes 2.0 module in the v1.3.0 publication.

Repository: https://github.com/FreeBIRDHub/freebird.semantic-integration-extensions.f-05-01

Import `prototype_repo_manifest.json` using the standard module repository workflow.

The manifest declares this module and its immediate dependencies at the coordinated release tag.

## What this module is for

F 05.01's reference cube mapping `M_F_05_01_REF_FINREP 3_3_0` assigns 13 EBA-to-FreeBIRD mappings, each
defined in `freebird.semantic-integrations.shared`. Up to v1.0.0, `freebird.semantic-integrations.f-05-01`
carried these 13 rows. From v1.1.0 that module carries the ECB content that `freebird.workspace.finrep-all`
pins instead: the single `F_05_01_ROUTINE_COORDINATES` assignment. This module keeps the 13 rows,
byte-identical, so that the BirdBench demo (`freebird.report-release.birdbench-demo`) can show F 05.01's
EBA-to-FreeBIRD mappings. Pinned together, the two modules union: same `CUBE_MAPPING_ID`, disjoint IDs and
`MAPPING_ID`s.

`PUBLICATION_PROVENANCE.json` records the payload checksum and the checksum of the module metadata it came from.
