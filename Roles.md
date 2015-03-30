## Why?

Hydra permissions, which are essentially read/write, seem to follow a file-system paradigm.  Digital objects, however, are not monads like files, but are fundamentally composite assets.  Also, file system permissions are easy and efficient to change at scale; digital repository objects (at least as we know them in Fedora/Hydra) are not.

However, even if efficiency were not an issue, "permissions" do not really reflect how a repository user (i.e., staff member) interacts with the system -- which is to say -- in a "role".  For example, as "curator", "contributor", etc.

Furthermore, creating a separation between roles (granted to users and groups) and permissions or privileges (conveyed by those roles) allows for changes in *policy* to occur without changing repository *data*, which seems like a good thing in general.

## Assumptions and Principles

- **A role class defines a role "type"** (see The Roles, below). Role classes should not be hierarchical or related by inheritance. Each role class should define the permissions it will convey when asserted through an instance.
- **A role instance is a "role assertion"**: it associates a role type (the class, which carries an RDF type) with an "agent" and a ["scope"](#Scopes) that defines the object(s) to which the assertion applies.
- **A user has a set of agents**: a Person agent (foaf:Person) representing the user as an individual, plus a set of Group agents (foaf:Group) representing the groups of which the user is a member.

## The Roles

| Role | Rights (non-normative) |
|------|--------|
| Viewer | Can read metadata and download derivative files |
| Downloader | Includes Viewer rights, plus can download the original file ("content" datastream) of a Component, Target or Attachment |
| Contributor | Includes Viewer rights, plus can add "subsidiary" objects (e.g, an Item is subsidiary to a Collection, a Component is subsidiary to an Item, etc.) |
| Metadata Editor | Includes Downloader rights, plus can edit descriptive metadata |
| Editor | Includes Contributor, Metadata Editor and Downloader rights, plus can edit content and structural metadata |
| Curator | Includes Editor rights, plus can set access controls (roles) |
| Owner | Includes Curator rights |

**Notes**

- The **Curator** role is granted to a Collection creator.  The privilege to create a Collection is not controlled by a role, but by membership in a Grouper group.
- The **Editor** role is granted to an object creator, excepting Collection objects (above).

## Scopes

A role instance has a scope which defines the object(s) to which it applies.

- **Resource** scope: The role applies to the object on which it is defined. This is default scope when a role is granted.
- **Policy** scope: The role applies to the objects governed by the object.  This scope currently is only available for a Collection, since it is the only object type which can have a governing relationship to other repository objects.

## Permissions

| Role | Permissions |
|------|--------|
| Viewer | read |
| Downloader | download (+ read) |
| Contributor | add_children (+ read) |
| Metadata Editor | edit (+ read) |
| Editor | upload, arrange (+ read, download, add_children, edit) |
| Curator | grant (+ read, download, add_children, edit, upload, arrange) |
| Owner | - (+ grant, read, download, add_children, edit, upload, arrange) |