## Collection

A conceptual and administrative entity containing a set of items.  Also provides default permissions (Hydra admin policy) for objects associated with the collection via an `isGovernedBy` relation.

| Predicate | Object |
|-----------|--------|
| info:fedora/fedora-system:def/relations-external#hasCollectionMember | Item |
| http://www.loc.gov/mix/v20/externalTarget#hasExternalTarget | Target |

## Item

A member of a collection - i.e., a "work" (e.g., photograph, book, article, sound recording, video, etc.)

| Predicate | Object |
|-----------|--------|
| info:fedora/fedora-system:def/relations-external#isMemberOfCollection | Collection |
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |
| info:fedora/fedora-system:def/relations-external#hasPart | Component |

## Component

A part of an item - e.g., a page, track, etc.

| Predicate | Object |
|-----------|--------|
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |
| info:fedora/fedora-system:def/relations-external#isPartOf | Item |
| http://www.loc.gov/mix/v20/externalTarget#hasExternalTarget | Target |

## Attachment

A miscellaneous asset associated with a collection - e.g., collection digitization QC information.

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
