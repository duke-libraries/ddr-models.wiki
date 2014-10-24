## Collection

Subject    | Predicate | Object |
-----------|-----------|--------|
Collection | info:fedora/fedora-system:def/relations-external#hasCollectionMember | Item |
Collection | http://www.loc.gov/mix/v20/externalTarget#hasExternalTarget | Target |

## Item

Subject | Predicate | Object |
--------|-----------|--------|
Item    | info:fedora/fedora-system:def/relations-external#isMemberOfCollection | Collection |
Item    | http://projecthydra.org/ns/relations#isGovernedBy | Collection |
Item    | info:fedora/fedora-system:def/relations-external#hasPart | Component |

## Component

Subject    | Predicate | Object |
-----------|-----------|--------|
Component  | http://projecthydra.org/ns/relations#isGovernedBy | Collection |
Component  | info:fedora/fedora-system:def/relations-external#isPartOf | Item |
Component  | http://www.loc.gov/mix/v20/externalTarget#hasExternalTarget | Target |

## Attachment

Subject    | Predicate | Object |
-----------|-----------|--------|
Attachment | http://projecthydra.org/ns/relations#isAttachedTo | Collection |
Attachment | http://projecthydra.org/ns/relations#isGovernedBy | Collection |

## Target

Subject | Predicate | Object |
--------|-----------|--------|
Target  | http://projecthydra.org/ns/relations#isGovernedBy | Collection |
Target  | http://www.loc.gov/mix/v20/externalTarget#isExternalTargetFor | Collection |
