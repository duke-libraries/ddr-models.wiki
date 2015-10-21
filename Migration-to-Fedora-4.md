## Questions

### adminMetadata

We moved all properties from datastream to object (HasAdminMetadata), except `access_role` due to issues with blank nodes in AF9/F4. `adminMetadata.access_role` was moved to the new `accessRoles` file (NtriplesRDFDatastream) under the property `roles`.

-> Would it be better to keep all the adminMetadata properties together?