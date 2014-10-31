## Collection

A conceptual and administrative entity containing a set of items.  Also provides default permissions (Hydra admin policy) for objects associated with the collection via an `isGovernedBy` relation.

| Predicate | Object |
|-----------|--------|
| info:fedora/fedora-system:def/relations-external#hasCollectionMember | Item |
| http://www.loc.gov/mix/v20/externalTarget#hasExternalTarget | Target |

## Item

A member of a collection - i.e., a "work" - the principal describable resource (has rich descriptive metadata).

Examples: photograph, book, article, sound recording, video, etc.

| Predicate | Object |
|-----------|--------|
| info:fedora/fedora-system:def/relations-external#isMemberOfCollection | Collection |
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |
| info:fedora/fedora-system:def/relations-external#hasPart | Component |

## Component

A part of an item; the principal content-bearing repository resource.

Examples: Page of a book, track of a recording, etc.

| Predicate | Object |
|-----------|--------|
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |
| info:fedora/fedora-system:def/relations-external#isPartOf | Item |
| http://www.loc.gov/mix/v20/externalTarget#hasExternalTarget | Target |

## Attachment

A miscellaneous content-bearing resource associated with a collection.

Example: A collection digitization QC information spreadsheet.

| Predicate | Object |
|-----------|--------|
| http://projecthydra.org/ns/relations#isAttachedTo | Collection |
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |

## Target

A digital scanner calibration artifact - see http://www.loc.gov/standards/mix/ and NISO Z39.87.

| Predicate | Object |
|-----------|--------|
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |
| http://www.loc.gov/mix/v20/externalTarget#isExternalTargetFor | Collection, Component |
