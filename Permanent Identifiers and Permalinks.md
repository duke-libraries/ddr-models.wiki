## Permanent Identifiers

The DDR will use the [EZID](http://ezid.cdlib.org) service for minting and creating unique permanent identifiers for repository objects.  This document described how permanent identifiers will be assigned and managed.

### Collections

Every Collection will have its permanent id set to a newly minted ARK -- e.g., `ark:/99999/fk40v8m851`.

### Items, Components, Attachments, Targets

Other repository objects will receive permanent ids generated from the Collection ARK plus the numeric portion of the object PID -- e.g., `ark:/99999/fk40v8m851/12345` for `duke:12345`.

Notes

- The numeric part of the PID is used merely for convenience since we know that, in the context of a given Collection, that number will be unique.  Once the permanent id has been assigned, the "PID part" should be considered logically disassociated from the PID per se.  For example, when an object is migrated from Fedora 3 to Fedora 4, its PID will change (the old PID will likely be retained as metadata), but the permanent id will not.

- Since the permanent id assigned will not have been created in EZID, the metadata and target URL will not be independently manageable.  However, we can "create" the EZID identifier for the permanent id at any time if this functionality is desired.

## EZID metadata

### Target (URL for resolution)

The initial target URL for all objects will be set to a concatenation of the base URL `https://repository.lib.duke.edu/id/` and the permanent id of the object -- e.g., `https://repository.lib.duke.edu/id/ark:/99999/fk40v8m851`.

NOTE: Objects which do not have their own EZID identifiers resolve according to the target of the Collection, according to the [suffix passthrough](https://confluence.ucop.edu/display/DataCite/Suffix+Passthrough+Explained) capability of the N2T resolver service.

### Status

The default status set by EZID is "public" -- see http://ezid.cdlib.org/doc/apidoc.html#identifier-status.

### Harvesting

By default EZID identifiers are "harvestable" by indexers.

### Profile

The metadata profile for each record will be set to "dc" -- see http://ezid.cdlib.org/doc/apidoc.html#profile-dc.

Specific metadata elements will be set as follows:

**dc.type**

- Collections - set to "Collection"
- Item 
  - set to first value of `dcterms:type` if present;
  - set to type of Component, if only one Component;
  - otherwise, leave unset
- Component, Attachment, Target
  - set to first value of `dcterms:type` if present;
  - set according to major content type  if possible -- e.g., "StillImage" for "image/*", etc.
  - otherwise, leave unset

**datacite.resourcetype**

EZID [recommends](http://ezid.cdlib.org/doc/apidoc.html#metadata-requirements-mapping) setting "datacite.resourcetype" regardless of the metadata profile used.

- Map value set for "dc.type" above to datacite term - see http://ezid.cdlib.org/doc/apidoc.html#profile-datacite
- Leave unset if "dc.type" is unset.

**dc.title**

Set to first value of `dcterms:title` if present.

**dc.date**

Set to first value of `dcterms:date` if present.

**dc.publisher**

Set to first value of `dcterms:publisher` if present.

**dc.creator**

Set to first value of `dcterms:creator` if present.

## Permalinks

Permalinks for all repository objects will be constructed as a concatenation of the base URL `http://id.library.duke.edu/` and the permanent id -- e.g., `http://id.library.duke.edu/ark:/99999/fk40v8m851`.

Permalink resolution will be managed by forwarding the request from `http://id.library.duke.edu` to `http://n2t.net` (N2T).  N2T will forward the request to the EZID target.