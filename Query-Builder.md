`Ddr::Models::QueryBuilder` is a class for generating query objects of the type `Ddr::Index::Query`.

## Examples

```ruby
query = Ddr::Index::Query.new do
  has_content
  absent :techmd_fits_version
  fields :id
  desc :object_create_date
  limit 10
end

query.pids.each do |pid|
  puts pid
  Resque.enqueue(Ddr::Jobs::FitsFileCharacterization, pid)
end
```

```ruby
query = Ddr::Index::Query.new do
  is_member_of_collection "duke:1"
end
```

```ruby
qry = Ddr::Index::Query.new { where fcrepo3_pid: 'duke:85498' }
```

```ruby
qry = Ddr::Index::Query.new do
  absent Ddr::Index::Fields::IS_GOVERNED_BY
  fields 'id'
end
```

```ruby
qry = Ddr::Index::Query.new do
  where is_external_target_for: collection_uri
end
```

```ruby
qry = Ddr::Index::Query.new do
  negative :workflow_state, 'published'
end
```

```ruby
qry = Ddr::Index::Query.new do
  negative :active_fedora_model, 'Attachment'
  negative :active_fedora_model, 'Target'
end
```
