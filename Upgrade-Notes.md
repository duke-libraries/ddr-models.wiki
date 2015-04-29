See also https://github.com/duke-libraries/ddr-models/releases.

## v2.0

- `config/grouper.yml` is no longer used and should be removed.  Instead, set env vars `GROUPER_URL`, `GROUPER_USER`, and `GROUPER_PASSWORD` in production. `GROUPER_TIMEOUT` is optional.
- `Ddr::Auth::GroupService` and `Ddr::Auth::RemoteGroupService` have been removed.  Use `Ddr::Auth::Groups.all` in place of `Ddr::Auth::RemoteGroupService#repository_groups` and `Ddr::Auth::Groups.build(user, env)` in place of the service constructors.
- Set env vars `LDAP_HOST` and `LDAP_BASE` in production.
- `Ddr::Auth` readers `everyone_group` and `authenticated_users_group` are deprecated and the writers have been removed.  Use `Ddr::Auth::Groups::PUBLIC` and `Ddr::Auth::Groups::REGISTERED`.
- VIPS is required for multires image derivative generation.  See http://www.vips.ecs.soton.ac.uk/index.php?title=Build_on_OS_X for OSX installation info.