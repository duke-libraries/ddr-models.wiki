### See the roles for an object
```ruby
obj.roles
```

### Grant a role on an object
```ruby
obj.roles.grant({ type: 'MetadataEditor', agent: 'foo@duke.edu', scope: 'resource' })
```