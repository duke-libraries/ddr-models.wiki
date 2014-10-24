## Collection

Relations:
- info:fedora/fedora-system:def/relations-external#hasCollectionMember (1..n) Item
- http://projecthydra.org/ns/relations#isAttachedTo (1..n) Attachment
- http://www.loc.gov/mix/v20/externalTarget#hasExternalTarget (1..n) Target

## Item

Relations:

- info:fedora/fedora-system:def/relations-external#isMemberOfCollection (n..1) Collection
- info:fedora/fedora-system:def/relations-external#hasPart (1..n) Component

## Component

Relations:

- info:fedora/fedora-system:def/relations-external#isPartOf (n..1) Item

## Attachment

## Target