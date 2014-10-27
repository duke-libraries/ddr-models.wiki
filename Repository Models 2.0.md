## Collection

| Predicate | Object |
|-----------|--------|
| info:fedora/fedora-system:def/relations-external#hasCollectionMember | Item |
| http://www.loc.gov/mix/v20/externalTarget#hasExternalTarget | GenericFile (Changed in 2.0) |

## Item

| Predicate | Object |
|-----------|--------|
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |
| info:fedora/fedora-system:def/relations-external#isMemberOfCollection | Collection |
| info:fedora/fedora-system:def/relations-external#hasPart | Component |
| (New in 2.0) hasRepresentation | GenericFile |

## Component

| Predicate | Object |
|-----------|--------|
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |
| info:fedora/fedora-system:def/relations-external#isPartOf | Item |
| (New in 2.0) hasRepresentation | GenericFile |

## GenericFile

New in Version 2.0. Subsumes version 1.0 models Attachment and Target.

| Predicate | Object |
|-----------|--------|
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |
| http://www.loc.gov/mix/v20/externalTarget#hasExternalTarget | GenericFile |
| http://www.loc.gov/mix/v20/externalTarget#isExternalTargetFor | GenericFile, Collection |
| http://projecthydra.org/ns/relations#isAttachedTo | Collection[, Item, Component, GenericFile?] |
| isRepresentationFor | Item, Component |
