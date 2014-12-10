## Permanent Identifiers

The DDR will use the [EZID](http://ezid.cdlib.org) service for minting and creating unique permanent identifiers for repository objects.  This document described how permanent identifiers will be assigned and managed.

## Identifier Assignment

Every object created in the repository will be assigned a newly minted ARK -- e.g., `ark:/99999/fk40v8m851`.  This identifier will considered "permanent" for practical purposes and should not be changed.  If an object is deleted from the repository, the EZID identifier status will be set to "unavailable", optionally recording a reason (e.g., "deleted")

## EZID metadata

### Target (URL for resolution)

The initial target URL for all objects will be set to a concatenation of the base URL `https://repository.lib.duke.edu/id/` and the permanent id of the object -- e.g., `https://repository.lib.duke.edu/id/ark:/99999/fk40v8m851`.

### Status

The default status set by EZID is "public" -- see http://ezid.cdlib.org/doc/apidoc.html#identifier-status.

### Harvesting

By default EZID identifiers are "harvestable" by indexers ("_export" metadata element set to "yes")

### Metadata Profile

The [metadata profile](http://ezid.cdlib.org/doc/apidoc.html#metadata-profiles) for each record will be set to "dc" (http://ezid.cdlib.org/doc/apidoc.html#profile-dc).

Specific "dc" profile elements will be set as follows:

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

**dc.title**

Set to first value of `dcterms:title` if present.

**dc.date**

Set to first value of `dcterms:date` if present.

**dc.publisher**

Set to first value of `dcterms:publisher` if present.

**dc.creator**

Set to first value of `dcterms:creator` if present.

### Other Metadata Elements

**datacite.resourcetype**

[EZID recommends](http://ezid.cdlib.org/doc/apidoc.html#metadata-requirements-mapping) setting "datacite.resourcetype" regardless of the metadata profile used.

- Map value set for "dc.type" above to datacite term - see http://ezid.cdlib.org/doc/apidoc.html#profile-datacite
- Leave unset if "dc.type" is unset.

**dc.identifier** (not included in the EZID "dc" profile)

Set to `internal_uri` -- e.g., `info:fedora/duke:1` for object having PID `duke:1`.

## Permalinks

Permalinks for all repository objects will be constructed as a concatenation of the base URL `http://id.library.duke.edu/` and the permanent id -- e.g., `http://id.library.duke.edu/ark:/99999/fk40v8m851`.

Permalink resolution will be managed by forwarding the request from `http://id.library.duke.edu` to `http://n2t.net` (N2T).  N2T will forward the request to the EZID target.