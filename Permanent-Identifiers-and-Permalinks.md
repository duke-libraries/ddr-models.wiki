This page outlines intentions, some of which may not yet be implemented.

## Permanent Identifiers

The DDR will use the [EZID](http://ezid.cdlib.org) service for minting and creating unique permanent identifiers for repository objects.  This document described how permanent identifiers will be assigned and managed.

## Identifier Assignment

- Every object created in the repository will be assigned a newly minted ARK -- e.g., `ark:/99999/fk40v8m851`.  This identifier will considered "permanent" for practical purposes and should not be changed.  

- Identifiers will be minted asynchronously by a cron job in order to avoid resource conflicts.

- If an object is deleted from the repository, the EZID identifier status will be set to "unavailable", optionally recording a reason (e.g., "deleted"). *Not implemented as of 3/10/15.*

## EZID metadata

### Profile

The initial value of the "_profile" metadata element will be set to "dc". (This may change to "erc".)

### Target (URL for resolution)

The initial target URL for all objects will be set to a concatenation of the base URL `https://repository.lib.duke.edu/id/` and the permanent id of the object -- e.g., `https://repository.lib.duke.edu/id/ark:/99999/fk40v8m851`.

### Status

The default status set by EZID is "public" -- see http://ezid.cdlib.org/doc/apidoc.html#identifier-status.

### Harvesting

By default EZID identifiers are NOT "harvestable" by indexers ("_export" metadata element set to "no")

## Permalinks

Permalinks for all repository objects will be constructed as a concatenation of the base URL `http://id.library.duke.edu/` and the permanent id -- e.g., `http://id.library.duke.edu/ark:/99999/fk40v8m851`.

Permalink resolution will be managed by forwarding the request from `http://id.library.duke.edu` to `http://n2t.net` (N2T).  N2T will forward the request to the EZID target.