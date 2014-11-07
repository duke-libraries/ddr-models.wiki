The following seemed to be the magic recipe for getting the tests (rake ci) to run properly after adding a new migration to db/migrate:

```ruby
rake app:db:drop
```

```ruby
rake app:db:setup
```

```ruby
rake app:db:migrate
```

Not positive that all of that is needed but it seemed to result in a properly updated schema.rb file at spec/dummy/db/schema.rb, such that the tests ran successfully.