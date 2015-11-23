***

![warning|width=60px,height=60px](https://raw.githubusercontent.com/wiki/projecthydra-labs/hydra-works/images/warning.jpg) **Warning:** The API has changed since it was originally documented.  This document is currently out of date.  Hopefully, it will be updated soon.  

In the mean time, there is one change to note for sure...

**You can only add to members.  You cannot add to filters.  Filters have become readonly.**

***

### Defining an aggregation with multiple filters...

```ruby
aggregates :members, predicate: Vocab::PCDMTerms.hasMember,
                     class_name: 'ActiveFedora::Base',
                     type_validator: type_validator

filters_association :members, as: :collections, condition: :works_collection?
filters_association :members, as: :generic_works, condition: :works_generic_works?
```

This example shows the aggregation defined in hydra-pcdm gem and filter associations defined for Hydra::Works::Collection.  Similar filters are defined in Hdyra::Works::GenericWorks.


### Using an aggregation with multiple filters...

##### create an instance of the object holding the aggregation (e.g. Hydra::Works::Collection, Hydra::Works::GenericWork)
```ruby
col1 = Hydra::Works::Collection.new
gw2 = Hydra::Works::GenericWork.new
```

##### validation of types
```ruby
col1.works_collection?            # => true
col1.works_generic_work?          # => false

gw1.works_collection?             # => false
gw1.works_generic_work?           # => true
```

##### update the aggregation without filtering

```ruby
parent_col.members = [gw1,col1]   # => [gw1,col1]
parent_col.members << gw2         # => [gw1,col1,gw2]
parent_col.members << col2        # => [gw1,col1,gw2,col2]
parent_col.members += [col3,gw3]  # => [gw1,col1,gw2,col2,col3,gw3]

parent_work.members = [gw1,gw2]   # => [gw1,gw2]
parent_work.members << gw3        # => [gw1,gw2,gw3]
parent_work.members += [gw4,gw5]  # => [gw1,gw2,gw3,gw4,gw5]
```

##### retrieve from the aggregation without filtering
```ruby
parent_col.members                # => [gw1,col1,gw2,col2,col3,gw3]
parent_col.member_ids             # => [gw1.id,col1.id,gw2.id,col2.id,col3.id,gw3.id]
parent_col.collection_ids         # => [col1.id,col2.id,col3.id]
parent_col.generic_work_ids       # => [gw1.id,gw2.id,gw3.id]

parent_work.members               # => [gw1,gw2,gw3,gw4,gw5]
parent_work.member_ids            # => [gw1.id,gw2.id,gw3.id,gw4.id,gw5.id]
```

##### update the aggregation with filtering

###### Examples that PASS filter validation
```ruby
parent_work.collections = [col1,col2,col3]    # => [col1,col2,col3]
parent_col.collections << col4                # => [col1,col2,col3,col4]
parent_col.collections += [col5,col6]         # => [col1,col2,col3,col4,col5,col6]

parent_col.generic_works = [col1,col2,col3]   # => [col1,col2,col3]
parent_col.generic_works << col4              # => [col1,col2,col3,col4]
parent_col.generic_works += [col5,col6]       # => [col1,col2,col3,col4,col5,col6]

parent_work.generic_works = [gw1,gw2,gw3]     # => [gw1,gw2,gw3]
parent_work.generic_works << gw4              # => [gw1,gw2,gw3,gw4]
parent_work.generic_works += [gw5,gw6]        # => [gw1,gw2,gw3,gw4,gw5,gw6]
```

###### Examples that FAIL filter validation
```ruby
parent_col.members = [gfile1]       # => SHOULD raise error, but doesn't -- raise ArgumentError - "Hydra::Works::GenericFile::Base with ID: gfile-1 was expected to works_collection?, but it was false"
parent_col.members << gfile2        # => SHOULD raise error, but doesn't -- raise ArgumentError - "Hydra::Works::GenericFile::Base with ID: gfile-2 was expected to works_collection?, but it was false"
parent_col.members += [gfile3]      # => SHOULD raise error, but doesn't -- raise ArgumentError - "Hydra::Works::GenericFile::Base with ID: gfile-3 was expected to works_collection?, but it was false"

_NOTE: Setting through #members methods only validates that the object being set is_a ActiveFedora::Base.  It should validate that only Hydra::Works::Collections and Hydra::Works::GenericWorks can be added as members.  Use methods #collections and #generic_works to insure proper validation._

parent_col.collections = [gw1]      # => raise ArgumentError - "Hydra::Works::GenericWork::Base with ID: gw-1 was expected to works_collection?, but it was false"
parent_col.collections << gw2       # => raise ArgumentError - "Hydra::Works::GenericWork::Base with ID: gw-2 was expected to works_collection?, but it was false"
parent_col.collections += [gw3]     # => raise ArgumentError - "Hydra::Works::GenericWork::Base with ID: gw-3 was expected to works_collection?, but it was false"

parent_col.generic_work = [col1]    # => raise ArgumentError - "Hydra::Works::Collection with ID: col-1 was expected to works_generic_work?, but it was false"
parent_col.generic_work << col2     # => raise ArgumentError - "Hydra::Works::Collection with ID: col-2 was expected to works_generic_work?, but it was false"
parent_col.generic_work += [col3]   # => raise ArgumentError - "Hydra::Works::Collection with ID: col-3 was expected to works_generic_work?, but it was false"

parent_work.members = [col1]       # => SHOULD raise error, but doesn't -- raise ArgumentError - "Hydra::Works::Collection with ID: col-1 was expected to works_generic_work?, but it was false"
parent_work.members << col2        # => SHOULD raise error, but doesn't -- raise ArgumentError - "Hydra::Works::Collection with ID: col-2 was expected to works_generic_work?, but it was false"
parent_work.members += [col3]      # => SHOULD raise error, but doesn't -- raise ArgumentError - "Hydra::Works::Collection with ID: col-3 was expected to works_generic_work?, but it was false"

_NOTE: Setting through #members methods only validates that the object being set is_a ActiveFedora::Base.  It should validate that only Hydra::Works::GenericWorks and Hydra::Works::GenericFiles can be added as members.  Use methods #generic_works and #generic_files to insure proper validation._

parent_work.generic_work = [col1]   # => raise ArgumentError - "Hydra::Works::Collection with ID: col-1 was expected to works_generic_work?, but it was false"
parent_work.generic_work << col2    # => raise ArgumentError - "Hydra::Works::Collection with ID: col-2 was expected to works_generic_work?, but it was false"
parent_work.generic_work += [col3]  # => raise ArgumentError - "Hydra::Works::Collection with ID: col-3 was expected to works_generic_work?, but it was false"
```

###### Examples that FAIL ancestor validation
```ruby
parent_col.collections = [parent_col]         # => raise ArgumentError: Hydra::Works::Collection with ID: parent-col failed to pass AncestorChecker validation

parent_col.collections = [col1]
col1.collections = [parent_col]               # => raise ArgumentError: Hydra::Works::Collection with ID: parent-col failed to pass AncestorChecker validation

parent_work.generic_work = [parent_work]      # => raise ArgumentError: Hydra::Works::GenericWork with ID: parent-work failed to pass AncestorChecker validation

parent_work.generic_work = [gw1]
gw1.generic_work = [parent_work]              # => raise ArgumentError: Hydra::Works::GenericWork with ID: parent-work failed to pass AncestorChecker validation
```

##### retrieve from the aggregation with filtering
```ruby
# setup
parent_col.members = [col1,col2,col3,gw1,gw2,gw3]

# retrieve
parent_col.collections                        # => [col1,col2,col3]
parent_col.collections_ids                    # => [col1.id,col2.id,col3.id]

parent_col.generic_work                       # => [gw1,gw2,gw3]
parent_col.generic_work_ids                   # => [gw1.id,gw2.id,gw3.id]

# setup
parent_work.members = [gw1,gw2,gw3]

parent_work.generic_work                      # => [gw1,gw2,gw3]
parent_work.generic_work_ids                  # => [gw1.id,gw2.id,gw3.id]
```


##### Remove item from aggregation without filtering
```ruby
# setup
parent_col.members = [col1,col2,col3,gw1,gw2,gw3]  # => [col1,col2,col3,gw1,gw2,gw3]

# remove
parent_col.members.delete(col2)               # => col2
parent_col.members                            # => [col1,col3,gw1,gw2,gw3]
parent_col.members.delete(gw1)                # => gw1
parent_col.members                            # => [col1,col3,gw2,gw3]

parent_col.members = []
parent_col.collections                        # => []
parent_col.generic_work                       # => []
parent_col.members                            # => []

# setup
parent_work.members = [gw1,gw2,gw3]  # => [gw1,gw2,gw3]

# remove
parent_work.members.delete(gw1)               # => gw1
parent_work.members                           # => [gw2,gw3]

parent_work.members = []
parent_work.generic_work                      # => []
parent_work.members                           # => []
```

##### Remove item from aggregation with filtering
```ruby
# setup
parent_col.members = [col1,col2,col3,gw1,gw2,gw3]  # => [col1,col2,col3,gw1,gw2,gw3]

# remove
parent_col.collections.delete(col2)           # => col2
parent_col.collections                        # => [col1,col3]
parent_col.generic_work                       # => [gw1,gw2,gw3]
parent_col.members                            # => [col1,col3,gw1,gw2,gw3]

# setup
parent_col.members = [col1,col2,col3,gw1,gw2,gw3]  # => [col1,col2,col3,gw1,gw2,gw3]

# remove
parent_col.collections = []
parent_col.collections                        # => []
parent_col.generic_work                       # => [gw1,gw2,gw3]
parent_col.members                            # => [gw1,gw2,gw3]

# setup
parent_col.members = [col1,col2,col3,gw1,gw2,gw3]  # => [col1,col2,col3,gw1,gw2,gw3]

# remove
parent_col.generic_work.delete(gw1)           # => gw1
parent_col.collections                        # => [col1,col2,col3]
parent_col.generic_work                       # => [gw2,gw3]
parent_col.members                            # => [col1,col2,col3,gw2,gw3]

# setup
parent_col.members = [col1,col2,col3,gw1,gw2,gw3]  # => [col1,col2,col3,gw1,gw2,gw3]

# remove
parent_col.generic_work = []
parent_col.collections                        # => [col1,col2,col3]
parent_col.generic_work                       # => []
parent_col.members                            # => [col1,col2,col3]

# setup
parent_work.members = [gw1,gw2,gw3]           # => [gw1,gw2,gw3]

# remove
parent_work.generic_work.delete(gw1)          # => gw1
parent_work.generic_work                      # => [gw2,gw3]
parent_work.members                           # => [gw2,gw3]

# setup
parent_work.members = [gw1,gw2,gw3]           # => [gw1,gw2,gw3]

# remove
parent_work.generic_work = []
parent_work.generic_work                      # => []
parent_work.members                           # => []
```
