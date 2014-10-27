**Namespaces**

```
target: http://www.loc.gov/mix/v20/externalTarget# 
hydra:  http://projecthydra.org/ns/relations#
fedora: info:fedora/fedora-system:def/relations-external#
ddr:    http://repository.lib.duke.edu/vocab/relations# (new in 2.0)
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
ddr:hasRepresentation       GenericFile (new in 2.0)
```

## Component

```
hydra:isGovernedBy    Collection 
fedora:isPartOf       Item
ddr:hasRepresentation GenericFile (new in 2.0) 
```

## GenericFile

**New in Version 2.0.** Subsumes version 1.0 models `Attachment` and `Target`.

```
hydra:isGovernedBy         Collection
target:hasExternalTarget   GenericFile
target:isExternalTargetFor GenericFile, Collection
hydra:isAttachedTo         Collection[, Item, Component, GenericFile?]
[ddr:isRepresentationFor   Item, Component]
```