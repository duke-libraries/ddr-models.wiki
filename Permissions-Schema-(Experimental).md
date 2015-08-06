```
descmd.read
descmd.update

techmd.read

amd.read
amd.update

content.read
content.update

metadata.read = descmd.read, techmd.read, amd.read
metadata.update = descmd.update, techmd.update, amd.update

read = metadata.read
download = content.read
update = metadata.update
replace = content.update
add_children
arrange
grant
```