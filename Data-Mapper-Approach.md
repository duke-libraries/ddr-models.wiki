### Domain Model

```
DescriptiveMetadata
AdministrativeMetadata
StructuralMetadata
TechnicalMetadata
```

--------------
| Collection |
--------------
| desc_md     |
| admin_md |
| items |
| attachments |
| thumbnail |

### Mapper

CollectionMapper
```
desc_md -> property / predicate mapping
admin_md -> property / predicate mapping
items -> relation
attachments -> relation
thumbnail -> file
```