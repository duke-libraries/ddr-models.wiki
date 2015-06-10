# Vica
## FileGrp
### Option A
Grouped by format and resolution (examples in METS Primer show this way)
```xml
<fileSec>
  <fileGrp ID="TIFF" USE="Master">
    <file GROUPID="viccb010010010" SEQ=1 ...>
      ...
    </file>
    ...
  </fileGrp>
  <fileGrp ID="PTIF" USE="Multires Derivative">
    <file GROUPID="viccb010010010" SEQ=1 ...>
      ...
    </file>
    ...
  </fileGrp> 
  <fileGrp ID="THUMBNAIL" USE="Thumbnail Derivative">
    <file GROUPID="viccb010010010" SEQ=1 ...>
      ...
    </file>
    ...
  </fileGrp> 
</fileSec>
```
### Option B
Grouped by component (Tripod2 METS does it this way)
```xml
<fileSec>
  <fileGrp ID="viccb010010010">
    <file USE="Master" ...>
      ...
    </file>
    <file USE="Multires Derivative" ...>
      ...
    </file>
    <file USE="Thumbnail" ...>
      ...
    </file>
  </fileGrp>
  <fileGrp ID="viccb010020010">
    <file USE="Master" ...>
      ...
    </file>
    <file USE="Multires Derivative" ...>
      ...
    </file>
    <file USE="Thumbnail" ...>
      ...
    </file>
  </fileGrp>
  ...
</fileSec>
```
## FLocat
```xml
<fileSec>
  <fileGrp ...>
    <file ...>
      <FLocat LOCTYPE="..." xlink:href="..." />
    </file>    
  </fileGrp>
  ...
</fileSec>
```
