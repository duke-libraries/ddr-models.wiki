**Namespaces**

```
target: http://www.loc.gov/mix/v20/externalTarget# 
hydra:  http://projecthydra.org/ns/relations#
fedora: info:fedora/fedora-system:def/relations-external#
```

## Collection

```
fedora:hasCollectionMember Item
target:hasExternalTarget   GenericFile (changed in 2.0)
```

## Item

```
hydra:isGovernedBy          Collection
fedora:isMemberOfCollection Collection
fedora:hasPart              Component
hasRepresentation           GenericFile (new in 2.0)
```

## Component

```
hydra:isGovernedBy Collection 
fedora:isPartOf    Item
hasRepresentation  GenericFile (new in 2.0) 
```

## GenericFile

**New in Version 2.0.** Subsumes version 1.0 models `Attachment` and `Target`.

```
hydra:isGovernedBy         Collection
target:hasExternalTarget   GenericFile
target:isExternalTargetFor GenericFile, Collection
hydra:isAttachedTo         Collection[, Item, Component, GenericFile?]
[isRepresentationFor       Item, Component]
```