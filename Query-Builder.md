`Ddr::Models::QueryBuilder` is a class for generating query objects of the type `Ddr::Index::Query`.

## Examples

```ruby
query = Ddr::Index::QueryBuilder.build do |builder|
  builder
    .filter(Ddr::Index::Filters::HAS_CONTENT)
    .absent(Ddr::Index::Fields::TECHMD_FITS_VERSION)
    .fields("id")
    .desc(Ddr::Index::Fields::OBJECT_CREATE_DATE)
    .limit(10)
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
