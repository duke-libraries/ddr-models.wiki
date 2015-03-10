See also https://github.com/duke-libraries/ddr-models/releases.

## v2.0

- `config/grouper.yml` is no longer used and should be removed.
- `GroupService` and `RemoteGroupService` have been removed from `Ddr::Auth`.  Use `Ddr::Auth::Groups.all` in place of `Ddr::Auth::RemoteGroupService#repository_groups`.
- Set env vars GROUPER_URL, GROUPER_USER, and GROUPER_PASSWORD in production.
- Set env vars LDAP_HOST and LDAP_BASE in production.