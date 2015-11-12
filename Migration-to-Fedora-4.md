## Questions

### adminMetadata

We moved all properties from datastream to object (HasAdminMetadata), except `access_role` due to issues with blank nodes in AF9/F4. `adminMetadata.access_role` will have to be migrated from its RDF representation to the new JSON format stored in `access_roles` on the AF9/F4 object.

```
old_roles = f3_obj.roles.as_json
new_roles = f4_obj.roles.grant *old_roles
```