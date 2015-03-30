## Why?

Hydra permissions, which are essentially read/write, seem to follow a file-system paradigm.  Digital objects, however, are not monads like files, but are fundamentally composite assets.  Also, file system permissions are easy and efficient to change at scale; digital repository objects (at least as we know them in Fedora/Hydra) are not.

However, even if efficiency were not an issue, "permissions" do not really reflect how a repository user (i.e., staff member) interacts with the system -- which is to say -- in a "role".  For example, as "curator", "contributor", etc.

Furthermore, creating a separation between roles (granted to users and groups) and permissions or privileges (conveyed by those roles) allows for changes in *policy* to occur without changing repository *data*, which seems like a good thing in general.

## Assumptions and Principles

- **A [role class](#roles) defines a role "type"**. 
  - Role classes should not be hierarchical or related by inheritance. 
  - Each role class should define the [permissions](#permissions) it will convey when asserted through an instance. 

- **A role instance is a "role assertion"**: it associates a role type (the class, which carries an RDF type) with an "agent" and a ["scope"](#scopes) that defines the object(s) to which the assertion applies.

- **A user "has" a set of [agents](#agents)**: a Person agent (foaf:Person) representing the user as an individual, plus a set of Group agents (foaf:Group) representing the groups of which the user is a member.

## Roles

Roles are intended to reflect concepts of repository usage by humans.  Thus the rights each role conveys is here defined in terms of what a person granted that role might reasonably expect to be able to do.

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

- The **Curator** role is granted to a Collection creator.  The privilege to create a Collection is not controlled by a role, but by membership in a special group.
- The **Editor** role is granted to an object creator, excepting Collection objects (above).

## Scopes

A role instance has a scope which defines the object(s) to which it applies. In **resource scope**, the role applies to the object on which it is defined. *This is default scope when a role is granted.*  In **policy scope** the role applies to the objects governed by the object on which it is defined (via isGovernedBy).  Policy scope is currently only available for a Collection, since it is the only object type which can have a governing relationship to other repository objects.

## Agents

Role-base access controls ultimately apply to **users**.  A User is an object that represents a human interacting with the system.  Access control assertions can apply to a user either "directly" to the user as an individual or "indirectly" to a group of which the user is a member.  In our role-based system, the objects of these assertions are Agents (foaf:Agent).  The individual user is represented by a Person agent (foaf:Person) and user's groups are represented by Group agents (foaf:Group).

## Permissions

At the level of the application at which access control is enforced, roles must be translated into data that can be used to answer the question: Can user X take action Y on object Z?  This data consists of permissions which are calculated based on role assignments.

| Role | Permissions |
|------|--------|
| Viewer | read |
| Downloader | download (+ read) |
| Contributor | add_children (+ read) |
| Metadata Editor | edit (+ read) |
| Editor | upload, arrange (+ read, download, add_children, edit) |
| Curator | grant (+ read, download, add_children, edit, upload, arrange) |
| Owner | - (+ grant, read, download, add_children, edit, upload, arrange) |

### How Effective Permissions Are Calculated

Let's say:

- Object O has admin policy A
- User U has group agents G1, G2, and G3 and person agent P

Then:

User U's effective permissions on object O are:

Permissions for roles granted to P on O in resource scope +
Permissions for roles granted to G1 on O in resource scope +
Permissions for roles granted to G2 on O in resource scope +
Permissions for roles granted to G3 on O in resource scope +
Permissions for roles granted to P on A in policy scope +
Permissions for roles granted to G1 on A in policy scope +
Permissions for roles granted to G2 on A in policy scope +
Permissions for roles granted to G3 on A in policy scope

