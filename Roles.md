| Role | Rights |
|------|--------|
| Viewer | Can read metadata and download derivative files |
| Downloader | Includes Viewer rights, plus can download the original file ("content" datastream) of a Component, Target or Attachment |
| Contributor | Includes Viewer rights, plus can add "subsidiary" objects (e.g, an Item is subsidiary to a Collection, a Component is subsidiary to an Item, etc.) |
| Metadata Editor | Includes Downloader rights, plus can edit descriptive metadata |
| Editor | Includes Contributor, Metadata Editor and Downloader rights, plus can edit content and structural metadata |
| Curator | Includes Editor rights, plus can set access controls (roles) |
| Owner | Includes Curator rights |

## Notes

- The **Curator** role is granted to a Collection creator.  The privilege to create a Collection is not controlled by a role, but by membership in a Grouper group.

- The **Editor** role is granted to an object (non-Collection) creator.

## Collection Role Scope

*Experimental*

On a Collection object, a role can be scoped:

- To the Collection object only (scope: object)
- To the objects governed by the Collection (scope: governed)
