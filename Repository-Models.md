## Collection

| Predicate | Object |
|-----------|--------|
| info:fedora/fedora-system:def/relations-external#hasCollectionMember | Item |
| http://www.loc.gov/mix/v20/externalTarget#hasExternalTarget | Target |

## Item

| Predicate | Object |
|-----------|--------|
| info:fedora/fedora-system:def/relations-external#isMemberOfCollection | Collection |
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |
| info:fedora/fedora-system:def/relations-external#hasPart | Component |

## Component

Subject    | Predicate | Object |
-----------|-----------|--------|
Component  | http://projecthydra.org/ns/relations#isGovernedBy | Collection |
Component  | info:fedora/fedora-system:def/relations-external#isPartOf | Item |
Component  | http://www.loc.gov/mix/v20/externalTarget#hasExternalTarget | Target |

## Attachment

| Predicate | Object |
|-----------|--------|
| http://projecthydra.org/ns/relations#isAttachedTo | Collection |
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |

## Target

| Predicate | Object |
|-----------|--------|
| http://projecthydra.org/ns/relations#isGovernedBy | Collection |
| http://www.loc.gov/mix/v20/externalTarget#isExternalTargetFor | Collection |
