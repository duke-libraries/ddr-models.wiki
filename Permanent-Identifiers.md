The DDR will use the [EZID](http://ezid.cdlib.org) service for minting and creating unique permanent identifiers for repository objects.  This document described how permanent identifiers will be assigned and managed.

### Collections

Every Collection will have its permanent id set to a newly minted ARK -- e.g., `ark:/99999/fk40v8m851`.

### Items, Components, Attachments, Targets

Other repository objects will receive permanent ids generated from the Collection ARK plus the numeric portion of the object PID -- e.g., `ark:/99999/fk40v8m851/12345` for `duke:12345`.

Notes

- The numeric part of the PID is used merely for convenience since we know that, in the context of a given Collection, that number will be unique.  Once the permanent id has been assigned, the "PID part" should be considered logically disassociated from the PID per se.  For example, when an object is migrated from Fedora 3 to Fedora 4, its PID will change (the old PID will likely be retained as metadata), but the permanent id will not.

- Since the permanent id assigned will not have been created in EZID, the metadata and target URL will not be independently manageable.  However, we can "create" the EZID identifier for the permanent id at any time if this functionality is desired.