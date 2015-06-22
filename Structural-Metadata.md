# Structural Metadata
## Implementation
```xml
<mets>
  <fileSec>
    <fileGrp USE="Component">
      <file ID="duke_5">
        <FLocat LOCTYPE="OTHER" xlink:href="info:fedora/duke:5" OTHERLOCTYPE="local" />
      </file>
      <file ID="duke_6">
        <FLocat LOCTYPE="OTHER" xlink:href="info:fedora/duke:6" OTHERLOCTYPE="local" />
      </file>
    </fileGrp>
  </fileSec>
  <structMap TYPE="default">
    <div ORDER="1">
      <fptr FILEID="duke_5" />
    </div>
    <div ORDER="2">
      <fptr FILEID="duke_6" />
    </div>
  </structMap>
</mets>
```

## Alternative Implementation
Considered but not chosen.  Unnecessarily complex.  Also, encodes knowledge (e.g., the names of datastreams) for which the structural metadata should not be responsible.  Responsibility for content and derivative access resides with the object models.

```xml
<mets>
  <fileSec>
    <fileGrp>
      <file ID="duke_5_content" USE="Master">
        <FLocat LOCTYPE="OTHER" xlink:href="info:fedora/duke:5/content" OTHERLOCTYPE="local" />
      </file>
      <file ID="duke_5_multiresimage" USE="Multires Derivative">
        <FLocat LOCTYPE="OTHER" xlink:href="info:fedora/duke:5/multiresImage" OTHERLOCTYPE="local" />
      </file>
      <file ID="duke_5_thumbnail" USE="Thumbnail">
        <FLocat LOCTYPE="OTHER" xlink:href="info:fedora/duke:5/thumbnail" OTHERLOCTYPE="local" />
      </file>
    </fileGrp>
    <fileGrp>
      <file ID="duke_6_content" USE="Master">
        <FLocat LOCTYPE="OTHER" xlink:href="info:fedora/duke:6/content" OTHERLOCTYPE="local" />
      </file>
      <file ID="duke_6_multiresimage" USE="Multires Derivative">
        <FLocat LOCTYPE="OTHER" xlink:href="info:fedora/duke:6/multiresImage" OTHERLOCTYPE="local" />
      </file>
      <file ID="duke_6_thumbnail" USE="Thumbnail">
        <FLocat LOCTYPE="OTHER" xlink:href="info:fedora/duke:6/thumbnail" OTHERLOCTYPE="local" />
      </file>
    </fileGrp>
  </fileSec>
  <structMap>
    <div ORDER="1">
      <fptr FILEID="duke_5_content" />
      <fptr FILEID="duke_5_multiresimage" />
      <fptr FILEID="duke_5_thumbnail" />
    </div>
    <div ORDER="2">
      <fptr FILEID="duke_6_content" />
      <fptr FILEID="duke_6_multiresimage" />
      <fptr FILEID="duke_6_thumbnail" />    
    </div>
  </structMap>
</mets>
```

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
### Options for xlink:href
- PID/datastream; e.g., `duke:1/content`, `duke:1/multiresImage`, `duke:1/thumbnail`.  This is what we used in the earlier `contentMetadata` work.
- dsLocation (probably only makes sense for external datastreams); e.g., `file:/srv/repo_deriv/multires_image_dev/7/5/84/75843886-8655-45ed-8a39-2f06f469e8af/kwlph010010020.ptif`