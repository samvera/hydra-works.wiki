# Goals
* Start the Rails console and run code interactively in the console
* Define an ActiveFedora model class for Collection, BibliographicWork, and BibliographicFile objects 
* Create objects for a collection and a bibliographic resource with its file that use your Collection, BibliographicWork, and BibliographicFile model classes
* See how objects are indexed into Solr
* See how and where objects and metadata are stored in Fedora
* Set indexers to manage how your metadata is indexed into Solr
* Re-index objects into Solr (update the Solr index based on any changes to an object)

# Explanation
We are going to create models using Hydra::Works which extends the concepts of Hydra::PCDM.  We will define models for a collection to hold bibliographic resource works which will hold bibliographic resource generic files.  These models will have sets of RDF statements which will describe the properties of the collection, bibliographic resource work, and file representing the bibliographic resource, respectively.

Once you've created an object and saved it in Fedora, you also want to be able to search for it in Solr.  ActiveFedora makes it easy to get your metadata into Solr and manage if/when/how your metadata is indexed. 

## Terminology

### PCDM
**pcdm-collection** can have collections and/or objects as members.  It is used for organization.

**pcdm-object** can have objects as members and can hold binary files.

![pcdm model 2015-09-14](https://raw.githubusercontent.com/wiki/projecthydra-labs/hydra-works/images/pcdm_model2.png)

### Hydra-Works

**works-collection** is a pcdm-collection that can have collections and/or generic_works as members.  It is used to organization.

**generic_work** is a pcdm-object that can have generic_works and/or generic_files as members.  A generic_work does not have files representing the work.  Each file of the work is added as a separate generic_file.

**generic_file** is a pcdm-object that can hold binary files.  Each generic_file has one content file that is the uploaded (or primary) document.  Each generic_file can also hold binary files representing alternate forms of the original content (i.e. derivatives).

![hydra-works model 2015-09-14](https://raw.githubusercontent.com/wiki/projecthydra-labs/hydra-works/images/works_model.png)

### Fedora

**object** refers to an object in the Fedora repository which can represent all the models of pcdm and hydra-works.


# Steps

### Step 1: Create a Collection model
Create a new file at `app/models/collection.rb`. We'll paste in this code:

```ruby
class Collection < ActiveFedora::Base
  include Hydra::Works::CollectionBehavior
  property :title, predicate: ::RDF::DC.title, multiple: false
end
```

This class extends from ActiveFedora::Base the abstract class which all ActiveFedora models should descend.  It includes Hydra::Works::CollectionBehavior to use the Hydra::Works behaviors for collections.  The code says, create one property called title, which will be expressed in RDF using the Dublin Core RDF title predicate.  Since multiple is set to false, there may only be one title on each Collection.

*NOTE:* The less than intuitive class name is to allow all names in the tutorial to be unique in the case where the PCDM models and Works models are all created in the same rails app.

### Step 2: Create a BibliographicWork model
Create a new file at `app/models/bibliographic_work.rb`. We'll paste in this code:

```ruby
class BibliographicWork < ActiveFedora::Base
  include Hydra::Works::GenericWorkBehavior
  property :title, predicate: ::RDF::DC.title, multiple: false
  property :author, predicate: ::RDF::DC.creator, multiple: false
  property :abstract, predicate: ::RDF::DC.abstract, multiple: false
end
```

This class extends from ActiveFedora::Base the abstract class which all ActiveFedora models should descend.  It includes Hydra::Works::GenericWorkBehavior to use the Hydra::Works behaviors for generic works.  The code says, create one property called title, which will be expressed in RDF using the Dublin Core RDF title predicate.  Since multiple is set to false, there may only be one title on each BibliographicWork.   Author and abstract are similar, except they uses the Dublin Core RDF 'creator' and 'abstract' predicates, respectively.

### Step 3: Create a BibliographicFile model
Create a new file at `app/models/bibliographic_file.rb`. We'll paste in this code:

```ruby
class BibliographicFile < ActiveFedora::Base
  include Hydra::Works::GenericFileBehavior
  property :title, predicate: ::RDF::DC.title, multiple: false
end
```

This class extends from ActiveFedora::Base the abstract class which all ActiveFedora models should descend.  It includes Hydra::Works::GenericFileBehavior to use the Hydra::Workds behaviors for generic files.  The code says, create one property called title, which will be expressed in RDF using the Dublin Core RDF title predicate.  Since multiple is set to false, there may only be one title on each BibliographicFile.

### Step 4: Commit your changes

Because this Lesson is long, let's go ahead and save periodically as we go.  Now that we've got our basic models defined, it's a great time to commit to git:

```text
git add .
git commit -m "Create initial collection, work, and generic file models using Hydra Works"
```

### Step 5: Start the Rails console

Let's take a look at how this class works.  We'll start the rails console by typing 

```bash
$ rails console
```

(Or you can abbreviate this as `rails c`.)

You should see something like `Loading development environment (Rails 4.2.0)`.  Now you're in a "[REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop)", or *interactive ruby console* that has all of your Rails application's code and configuration loaded. 

### Step 6: In the console, create a collection

Let's create a new Collection instance. I've shown the expected output after each command:

```text
col = Collection.new(id: 'col-1')
ActiveFedora: loading fedora config from /Users/elr37/Documents/__DEVELOPMENT__/__SUFIA_SPRINT/2015-09-04/hydra-hydra-works-demo/config/fedora.yml
ActiveFedora: loading solr config from /Users/elr37/Documents/__DEVELOPMENT__/__SUFIA_SPRINT/2015-09-04/hydra-hydra-works-demo/config/solr.yml
Attempted to init base path `dev`, but it already exists
=> #<Collection id: "col-1", title: nil, head_id: nil, tail_id: nil>

col.title = "Works by Edgar Allan Poe"
=> "Works by Edgar Allan Poe"

col.save
=> true

puts col.resource.dump(:ttl)

<http://127.0.0.1:8983/fedora/rest/dev/col-1> a <http://www.w3.org/ns/ldp#RDFSource>,
     <http://www.w3.org/ns/ldp#Container>,
     <http://www.jcp.org/jcr/nt/1.0folder>,
     <http://www.jcp.org/jcr/nt/1.0hierarchyNode>,
     <http://www.jcp.org/jcr/nt/1.0base>,
     <http://www.jcp.org/jcr/mix/1.0created>,
     <http://pcdm.org/models#Collection>,
     <http://fedora.info/definitions/v4/repository#Container>,
     <http://projecthydra.org/works/models#Collection>,
     <http://fedora.info/definitions/v4/repository#Resource>,
     <http://www.jcp.org/jcr/mix/1.0lastModified>,
     <http://www.jcp.org/jcr/mix/1.0referenceable>;
   <http://purl.org/dc/terms/title> "Works by Edgar Allan Poe";
   <http://fedora.info/definitions/v4/repository#created> "2015-09-18T21:21:39.477Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
   <http://fedora.info/definitions/v4/repository#createdBy> "bypassAdmin";
   <http://fedora.info/definitions/v4/repository#exportsAs> <http://127.0.0.1:8983/fedora/rest/dev/col-1/fcr:export?format=jcr/xml>;
   <http://fedora.info/definitions/v4/repository#hasParent> <http://127.0.0.1:8983/fedora/rest/dev>;
   <http://fedora.info/definitions/v4/repository#lastModified> "2015-09-18T21:21:39.477Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
   <http://fedora.info/definitions/v4/repository#lastModifiedBy> "bypassAdmin";
   <http://fedora.info/definitions/v4/repository#mixinTypes> "ns002:Collection",
     "fedora:Container",
     "ns006:Collection",
     "fedora:Resource";
   <http://fedora.info/definitions/v4/repository#primaryType> "nt:folder";
   <http://fedora.info/definitions/v4/repository#writable> true;
   <info:fedora/fedora-system:def/model#hasModel> "Collection" .

<http://127.0.0.1:8983/fedora/rest/dev/col-1/fcr:export?format=jcr/xml> <http://purl.org/dc/elements/1.1/format> <http://fedora.info/definitions/v4/repository#jcr/xml> .
=> nil
```

We've created a new Collection object in the repository.  You can see that it has a URI (Fedora Commons persistence identifier) of 'http://127.0.0.1:8983/fedora/rest/dev/col-1' (default username/password  `fedoraAdmin/fedoraAdmin`).  Because you set title, you can see it is also stored in the RDF graph.  We can use those values by calling their accessors.

```text
col.title
 => "Works by Edgar Allan Poe"
```

Finally we'll get the Fedora URI and the abbreviated version (`id`) of the object:

```text
col.uri
=> #<RDF::URI:0x3fc6d63f0854 URI:http://127.0.0.1:8983/fedora/rest/dev/col-1>
col.id
=> "col-1"
```

Validate hydra-works model type:

```
col.works_collection?
=> true
col.works_generic_work?
=> false
col.works_generic_file?
=> false

col.pcdm_collection?
=> true
col.pcdm_object?
=> false
```

Reference: How to retrieve a saved collection?

```
col = Collection.find("col-1")
```

NOTE: This is useful if you have to take a break from the tutorial and want to get the objects back.  You can't use new twice with the same id.

### Step 7: In the console, create a bibliographic resource work

Let's create a new BibliographicWork instance. I've shown the expected output after each command:

```text
bw = BibliographicWork.new(id: 'work-1')
=> #<BibliographicWork id: "work-1", title: nil, author: nil, abstract: nil, head_id: nil, tail_id: nil>

bw.title = "The Raven"
=> "The Raven"

bw.author = "Poe, Edgar Allan"
=> "Poe, Edgar Allan"

bw.abstract = "A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of 'forgotten lore'."
=> "A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of 'forgotten lore'."

bw.save
=> true

puts bw.resource.dump(:ttl)

<http://127.0.0.1:8983/fedora/rest/dev/work-1> a <http://www.w3.org/ns/ldp#RDFSource>,
     <http://www.w3.org/ns/ldp#Container>,
     <http://www.jcp.org/jcr/nt/1.0folder>,
     <http://www.jcp.org/jcr/nt/1.0hierarchyNode>,
     <http://www.jcp.org/jcr/nt/1.0base>,
     <http://www.jcp.org/jcr/mix/1.0created>,
     <http://fedora.info/definitions/v4/repository#Container>,
     <http://fedora.info/definitions/v4/repository#Resource>,
     <http://projecthydra.org/works/models#GenericWork>,
     <http://pcdm.org/models#Object>,
     <http://www.jcp.org/jcr/mix/1.0lastModified>,
     <http://www.jcp.org/jcr/mix/1.0referenceable>;
   <http://purl.org/dc/terms/title> "The Raven";
   <http://fedora.info/definitions/v4/repository#created> "2015-09-18T21:23:18.121Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
   <http://fedora.info/definitions/v4/repository#createdBy> "bypassAdmin";
   <http://fedora.info/definitions/v4/repository#exportsAs> <http://127.0.0.1:8983/fedora/rest/dev/work-1/fcr:export?format=jcr/xml>;
   <http://fedora.info/definitions/v4/repository#hasParent> <http://127.0.0.1:8983/fedora/rest/dev>;
   <http://fedora.info/definitions/v4/repository#lastModified> "2015-09-18T21:23:18.121Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
   <http://fedora.info/definitions/v4/repository#lastModifiedBy> "bypassAdmin";
   <http://fedora.info/definitions/v4/repository#mixinTypes> "fedora:Container",
     "fedora:Resource",
     "ns006:GenericWork",
     "ns002:Object";
   <http://fedora.info/definitions/v4/repository#primaryType> "nt:folder";
   <http://fedora.info/definitions/v4/repository#writable> true;
   <http://purl.org/dc/terms/abstract> "A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of 'forgotten lore'.";
   <http://purl.org/dc/terms/creator> "Poe, Edgar Allan";
   <info:fedora/fedora-system:def/model#hasModel> "BibliographicWork" .

<http://127.0.0.1:8983/fedora/rest/dev/work-1/fcr:export?format=jcr/xml> <http://purl.org/dc/elements/1.1/format> <http://fedora.info/definitions/v4/repository#jcr/xml> .
=> nil
```

We've created a new bibliographic resource work in the repository.  You can see that it has a URI (Fedora Commons persistence identifier) of 'http://127.0.0.1:8983/fedora/rest/dev/work-1' (default username/password  `fedoraAdmin/fedoraAdmin`).  Because you set title, author, and abstract, you can see they are also stored in the RDF graph.  We can use those values by calling their accessors.

```text
bw.author
=> "Poe, Edgar Allan"
bw.title
=> "The Raven"
bw.abstract
=> "A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of 'forgotten lore'."
```

Finally we'll get the Fedora URI and the abbreviated version (`id`) of the object:

```text
bw.uri
=> #<RDF::URI:0x3ffe7839ab64 URI:http://127.0.0.1:8983/fedora/rest/dev/work-1>
bw.id
=> "work-1"
```

Validate hydra-works model type:

```
bw.works_collection?
=> false
bw.works_generic_work?
=> true
bw.works_generic_file?
=> false

bw.pcdm_collection?
=> false
bw.pcdm_object?
=> true
```

Reference: How to retrieve a saved bibliographic resource work?

```
bw = BibliographicWork.find("work-1")
```

NOTE: This is useful if you have to take a break from the tutorial and want to get the objects back.  You can't use new twice with the same id.

### Step 8: In the console, create a bibliographic resource file

Let's create a new BibliographicFile instance. I've shown the expected output after each command:

```text
bf = BibliographicFile.new(id: 'gfile-1')
=> #<BibliographicFile id: "gfile-1", title: nil, head_id: nil, tail_id: nil>

bf.title = "The Raven pdf"
=> "The Raven pdf"

bf.save
=> true

puts bf.resource.dump(:ttl)

<http://127.0.0.1:8983/fedora/rest/dev/gfile-1> a <http://www.w3.org/ns/ldp#RDFSource>,
     <http://www.w3.org/ns/ldp#Container>,
     <http://www.jcp.org/jcr/nt/1.0folder>,
     <http://www.jcp.org/jcr/nt/1.0hierarchyNode>,
     <http://www.jcp.org/jcr/nt/1.0base>,
     <http://www.jcp.org/jcr/mix/1.0created>,
     <http://fedora.info/definitions/v4/repository#Container>,
     <http://fedora.info/definitions/v4/repository#Resource>,
     <http://projecthydra.org/works/models#GenericFile>,
     <http://pcdm.org/models#Object>,
     <http://www.jcp.org/jcr/mix/1.0lastModified>,
     <http://www.jcp.org/jcr/mix/1.0referenceable>;
   <http://purl.org/dc/terms/title> "The Raven pdf";
   <http://fedora.info/definitions/v4/repository#created> "2015-09-18T21:24:38.67Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
   <http://fedora.info/definitions/v4/repository#createdBy> "bypassAdmin";
   <http://fedora.info/definitions/v4/repository#exportsAs> <http://127.0.0.1:8983/fedora/rest/dev/gfile-1/fcr:export?format=jcr/xml>;
   <http://fedora.info/definitions/v4/repository#hasParent> <http://127.0.0.1:8983/fedora/rest/dev>;
   <http://fedora.info/definitions/v4/repository#lastModified> "2015-09-18T21:24:38.67Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
   <http://fedora.info/definitions/v4/repository#lastModifiedBy> "bypassAdmin";
   <http://fedora.info/definitions/v4/repository#mixinTypes> "fedora:Container",
     "fedora:Resource",
     "ns006:GenericFile",
     "ns002:Object";
   <http://fedora.info/definitions/v4/repository#primaryType> "nt:folder";
   <http://fedora.info/definitions/v4/repository#writable> true;
   <info:fedora/fedora-system:def/model#hasModel> "BibliographicFile" .

<http://127.0.0.1:8983/fedora/rest/dev/gfile-1/fcr:export?format=jcr/xml> <http://purl.org/dc/elements/1.1/format> <http://fedora.info/definitions/v4/repository#jcr/xml> .
=> nil
```

We've created a new bibliographic resource file in the repository.  You can see that it has a URI (Fedora Commons persistence identifier) of 'http://127.0.0.1:8983/fedora/rest/dev/gfile-1' (default username/password  `fedoraAdmin/fedoraAdmin`).  Because you set title, author, and abstract, you can see they are also stored in the RDF graph.  We can use those values by calling their accessors.

```text
bf.title
=> "The Raven"
```

Finally we'll get the Fedora URI and the abbreviated version (`id`) of the object:

```text
bf.uri
=> #<RDF::URI:0x3ffe777dc4d0 URI:http://127.0.0.1:8983/fedora/rest/dev/gfile-1>
bf.id
=> "gfile-1"
```

Validate hydra-works model type:

```
bf.works_collection?
=> false
bf.works_generic_work?
=> false
bf.works_generic_file?
=> true

bf.pcdm_collection?
=> false
bf.pcdm_object?
=> true
```

Reference: How to retrieve a saved bibliographic resource file?

```
bf = BibliographicFile.find("gfile-1")
```

NOTE: This is useful if you have to take a break from the tutorial and want to get the objects back.  You can't use new twice with the same id.

### Step 9: In the console, add BibliographicWork to Collection and BibliographicFile to BibliographicWork

Add a work into a collection and add a generic file into a work (all created in previous steps):

```
col.generic_works << bw
=> [#<BibliographicWork id: "work-1", title: "The Raven", author: "Poe, Edgar Allan", abstract: "A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of 'forgotten lore'.", head_id: nil, tail_id: nil>]
col.save
=> true

bw.generic_files << bf
=> [#<BibliographicFile id: "gfile-1", title: "The Raven pdf", head_id: nil, tail_id: nil>]
bw.save
=> true
```

See a list of all works in a collection and all generic files in a work and their reverse relationships:
```
col.generic_works
=> [#<BibliographicWork id: "work-1", title: "The Raven", author: "Poe, Edgar Allan", head_id: nil, tail_id: nil>]

bw.in_collections
=> [#<Collection id: "col-1", title: "Works by Edgar Allan Poe", head_id: nil, tail_id: nil>]

bw.generic_files
=> [#<BibliographicFile id: "gfile-1", title: "The Raven pdf", head_id: nil, tail_id: nil>]

bf.in_generic_works
=> [#<BibliographicWork id: "work-1", title: "The Raven", author: "Poe, Edgar Allan", abstract: "A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of 'forgotten lore'.", head_id: nil, tail_id: nil>]
```

There are several other methods that can be used to add a pcdm-object to a pcdm-collection.  They are shown here for reference.

```
# FOR REFERENCE ONLY
col.objects = [b1, b2, b3]
col.objects += [b4, b5]
col.objects << b6
```

See [[Aggregations API Documentation]] for more information.

### Step 10: See what your Collection looks like in Fedora and Solr

If we go to the URI of your collection in a browser; i.e. [http://127.0.0.1:8983/fedora/rest/dev/col-1](http://127.0.0.1:8983/fedora/rest/dev/col-1), we should see what it looks like in Fedora.  In the properties section you should see the attributes we set:

![screen shot 2015-09-12](https://raw.githubusercontent.com/wiki/projecthydra-labs/hydra-works/images/fedora_col-1.png)

Let's also see that this collection has been ingested into the Solr search index. If you followed the example and used col-1 for your collection's ID, the solr page will be [[http://localhost:8983/solr/select?q=col-1]] - the generic pattern looks like this: [[http://localhost:8983/solr/select?q=XXX]] and replace the `XXX` with the `id` from your console session. The page should look like the sample below.  Note that, at this point, the title has not been indexed in solr.  You only get fields like `system_create_dtsi`, `system_modified_dtsi`, `id`, `object_profile_ssm`, and `has_model_ssim`.  In the next step we will modify our Collection model to add the collection metadata to the solr document.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<response>
  <lst name="responseHeader">
    <int name="status">0</int>
    <int name="QTime">66</int>
    <lst name="params">
      <str name="q">col-1</str>
    </lst>
  </lst>
  <result name="response" numFound="1" start="0" maxScore="0.12829255">
    <doc>
      <date name="system_create_dtsi">2015-09-18T21:21:39Z</date>
      <date name="system_modified_dtsi">2015-09-18T21:21:39Z</date>
      <str name="active_fedora_model_ssi">Collection</str>
      <arr name="has_model_ssim">
        <str>Collection</str>
      </arr>
      <str name="id">col-1</str>
      <arr name="object_profile_ssm">
        <str>{"id":"col-1","title":"Works by Edgar Allan Poe","head_id":null,"tail_id":null}</str>
      </arr>
      <long name="_version_">1512687586453225472</long>
      <date name="timestamp">2015-09-18T21:21:39.905Z</date>
      <float name="score">0.12829255</float>
    </doc>
  </result>
  <lst name="facet_counts">
    <lst name="facet_queries"/>
    <lst name="facet_fields">
      <lst name="active_fedora_model_ssi">
        <int name="Collection">1</int>
      </lst>
      <lst name="object_type_si"/>
    </lst>
    <lst name="facet_dates"/>
    <lst name="facet_ranges"/>
    <lst name="facet_intervals"/>
  </lst>
  <lst name="spellcheck">
    <lst name="suggestions">
      <bool name="correctlySpelled">true</bool>
    </lst>
  </lst>
</response>
```

### Step 11: See what your bibliographic work looks like in Fedora and Solr

If we go to the URI of your object in a browser; i.e. [http://127.0.0.1:8983/fedora/rest/dev/work-1](http://127.0.0.1:8983/fedora/rest/dev/work-1), we should see what it looks like in Fedora.  In the properties section you should see the attributes we set:

![screen shot 2015-09-12](https://raw.githubusercontent.com/wiki/projecthydra-labs/hydra-works/images/fedora_work-1.png)

Let's also see that this bibliographic resource work has been ingested into the Solr search index. If you followed the example and used work-1 for your bibliographic resource work's ID, the solr page will be [[http://localhost:8983/solr/select?q=work-1]] - the generic pattern looks like this: [[http://localhost:8983/solr/select?q=XXX]] and replace the `XXX` with the `id` from your console session. The page should look like the sample below.  Note that, at this point, the title, author, and abstract have not been indexed in solr.  You only get fields like `system_create_dtsi`, `system_modified_dtsi`, `id`, `object_profile_ssm`, and `has_model_ssim`.  In the next step we will modify our BibliographicWork model to add the bibliographic resource work metadata to the solr document.

```xml
<response>
  <lst name="responseHeader">
    <int name="status">0</int>
    <int name="QTime">2</int>
    <lst name="params">
      <str name="q">work-1</str>
    </lst>
  </lst>
  <result name="response" numFound="1" start="0" maxScore="0.12829255">
    <doc>
      <date name="system_create_dtsi">2015-09-18T21:23:18Z</date>
      <date name="system_modified_dtsi">2015-09-18T21:23:18Z</date>
      <str name="active_fedora_model_ssi">BibliographicWork</str>
      <arr name="has_model_ssim">
        <str>BibliographicWork</str>
      </arr>
      <str name="id">work-1</str>
      <arr name="object_profile_ssm">
        <str>{"id":"work-1","title":"The Raven","author":"Poe, Edgar Allan","abstract":"A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of 'forgotten lore'.","head_id":null,"tail_id":null}</str>
      </arr>
      <long name="_version_">1512687848300478464</long>
      <date name="timestamp">2015-09-18T21:25:49.663Z</date>
      <float name="score">0.12829255</float>
    </doc>
  </result>
  <lst name="facet_counts">
    <lst name="facet_queries"/>
    <lst name="facet_fields">
      <lst name="active_fedora_model_ssi">
        <int name="BibliographicWork">1</int>
      </lst>
      <lst name="object_type_si"/>
    </lst>
    <lst name="facet_dates"/>
    <lst name="facet_ranges"/>
    <lst name="facet_intervals"/>
  </lst>
  <lst name="spellcheck">
    <lst name="suggestions">
      <bool name="correctlySpelled">true</bool>
    </lst>
  </lst>
</response>
```

### Step 12: See what your bibliographic file looks like in Fedora and Solr

If we go to the URI of your object in a browser; i.e. [http://127.0.0.1:8983/fedora/rest/dev/gfile-1](http://127.0.0.1:8983/fedora/rest/dev/gfile-1), we should see what it looks like in Fedora.  In the properties section you should see the attributes we set:

![screen shot 2015-09-12](https://raw.githubusercontent.com/wiki/projecthydra-labs/hydra-works/images/fedora_gfile-1.png)

Let's also see that this bibliographic resource file has been ingested into the Solr search index. If you followed the example and used gfile-1 for your bibliographic resource file's ID, the solr page will be [[http://localhost:8983/solr/select?q=gfile-1]] - the generic pattern looks like this: [[http://localhost:8983/solr/select?q=XXX]] and replace the `XXX` with the `id` from your console session. The page should look like the sample below.  Note that, at this point, the title has not been indexed in solr.  You only get fields like `system_create_dtsi`, `system_modified_dtsi`, `id`, `object_profile_ssm`, and `has_model_ssim`.  In the next step we will modify our BibliographicFile model to add the bibliographic resource file metadata to the solr document.

```xml
<response>
  <lst name="responseHeader">
    <int name="status">0</int>
    <int name="QTime">3</int>
    <lst name="params">
      <str name="q">gfile-1</str>
    </lst>
  </lst>
  <result name="response" numFound="1" start="0" maxScore="0.12829255">
    <doc>
      <date name="system_create_dtsi">2015-09-18T21:24:38Z</date>
      <date name="system_modified_dtsi">2015-09-18T21:24:38Z</date>
      <str name="active_fedora_model_ssi">BibliographicFile</str>
      <arr name="has_model_ssim">
        <str>BibliographicFile</str>
      </arr>
      <str name="id">gfile-1</str>
      <arr name="object_profile_ssm">
        <str>
          {"id":"gfile-1","title":"The Raven pdf","head_id":null,"tail_id":null}
        </str>
      </arr>
      <long name="_version_">1512687863018291200</long>
      <date name="timestamp">2015-09-18T21:26:03.699Z</date>
      <float name="score">0.12829255</float>
    </doc>
  </result>
  <lst name="facet_counts">
    <lst name="facet_queries"/>
    <lst name="facet_fields">
      <lst name="active_fedora_model_ssi">
        <int name="BibliographicFile">1</int>
      </lst>
      <lst name="object_type_si"/>
    </lst>
    <lst name="facet_dates"/>
    <lst name="facet_ranges"/>
    <lst name="facet_intervals"/>
  </lst>
  <lst name="spellcheck">
    <lst name="suggestions">
      <bool name="correctlySpelled">true</bool>
    </lst>
  </lst>
</response>
```

### Step 13: In the console, see how your collection, bibliographic work, and bibliographic file metadata are indexed into Solr

The to_solr method is what generates the solr document for your objects.  To see the full solr document for the collection, bibliographic resource work, and bibliographic resource file we created, call:

```text
col.to_solr
=> {"system_create_dtsi"=>"2015-09-21T01:50:40Z", "system_modified_dtsi"=>"2015-09-21T01:54:28Z", "active_fedora_model_ssi"=>"Collection", "has_model_ssim"=>["Collection"], :id=>"col-1", "object_profile_ssm"=>"{\"id\":\"col-1\",\"title\":\"Works by Edgar Allan Poe\",\"head_id\":\"col-1/members/40cee069-3ca6-4447-a531-a4f6555e8ca0\",\"tail_id\":\"col-1/members/40cee069-3ca6-4447-a531-a4f6555e8ca0\"}", "first_ssim"=>["col-1/members/40cee069-3ca6-4447-a531-a4f6555e8ca0"], "last_ssim"=>["col-1/members/40cee069-3ca6-4447-a531-a4f6555e8ca0"], "object_ids_ssim"=>["work-1"], "member_ids_ssim"=>["work-1"], "collection_ids_ssim"=>[]}

bw.to_solr
=> {"system_create_dtsi"=>"2015-09-21T01:51:55Z", "system_modified_dtsi"=>"2015-09-21T01:51:55Z", "active_fedora_model_ssi"=>"BibliographicWork", "has_model_ssim"=>["BibliographicWork"], :id=>"work-1", "object_profile_ssm"=>"{\"id\":\"work-1\",\"title\":\"The Raven\",\"author\":\"Poe, Edgar Allan\",\"abstract\":\"A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of "forgotten lore.\",\"head_id\":\"work-1/members/87a766a2-c7ba-4875-898d-fd51f78ea437\",\"tail_id\":\"work-1/members/87a766a2-c7ba-4875-898d-fd51f78ea437\"}", "first_ssim"=>["work-1/members/87a766a2-c7ba-4875-898d-fd51f78ea437"], "last_ssim"=>["work-1/members/87a766a2-c7ba-4875-898d-fd51f78ea437"], "object_ids_ssim"=>["gfile-1"]}

bf.to_solr
=> {"system_create_dtsi"=>"2015-09-21T01:53:36Z", "system_modified_dtsi"=>"2015-09-21T01:53:36Z", "active_fedora_model_ssi"=>"BibliographicFile", "has_model_ssim"=>["BibliographicFile"], :id=>"gfile-1", "object_profile_ssm"=>"{\"id\":\"gfile-1\",\"title\":\"The Raven pdf\",\"head_id\":null,\"tail_id\":null}", "object_ids_ssim"=>[]}
```

As you can see, the the author, title, and abstract values are not indexed (excluding `object_profile_ssm`).

Once you're done, exit the console by typing ```exit```

### Step 14: Change how your collection, bibliographic work, and bibliographic file metadata are indexed into Solr

To make the Collection model index title, you need to reopen `app/models/collection.rb` and change the class to look like this:

```ruby
class Collection < ActiveFedora::Base
  include Hydra::Works::CollectionBehavior
  property :title, predicate: ::RDF::DC.title, multiple: false do |index|
    index.as :stored_searchable
  end
end
```

To make the BibliographicWork model index the author, title, and abstract fields, you need to reopen `app/models/bibliographic_work.rb` and change the class to look like this:

```ruby
class BibliographicWork < ActiveFedora::Base
  include Hydra::Works::GenericWorkBehavior
  property :title, predicate: ::RDF::DC.title, multiple: false do |index|
    index.as :stored_searchable
  end
  property :author, predicate: ::RDF::DC.creator, multiple: false do |index|
    index.as :stored_searchable
  end
  property :abstract, predicate: ::RDF::DC.abstract, multiple: false do |index|
    index.as :stored_searchable
  end
end
```

To make the BibliographicFile model index title field, you need to reopen `app/models/bibliographic_file.rb` and change the class to look like this:

```ruby
class BibliographicFile < ActiveFedora::Base
  include Hydra::Works::GenericFileBehavior
  property :title, predicate: ::RDF::DC.title, multiple: false do |index|
    index.as :stored_searchable
  end
end
```

**Note:** Because we have made changes to our Ruby code that we want to use, we need to restart the Rails console so that it will reload all of the code, including our latest changes.

Now, **restart the rails console** and we can load the objects we previously created:

```text
col = Collection.find("col-1")
=> #<Collection id: "col-1", title: "Works by Edgar Allan Poe", head_id: "col-1/members/40cee069-3ca6-4447-a531-a4f6555e8ca0", tail_id: "col-1/members/40cee069-3ca6-4447-a531-a4f6555e8ca0">
bw = BibliographicWork.find("work-1")
=> #<BibliographicWork id: "work-1", title: "The Raven", author: "Poe, Edgar Allan", abstract: "A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of 'forgotten lore'.", head_id: nil, tail_id: nil>
bf = BibliographicFile.find("gfile-1")
=> #<BibliographicFile id: "gfile-4", title: "The Raven pdf", head_id: nil, tail_id: nil>
```

Check and see that to_solr includes the title, author, and abstract fields.

```text
col.to_solr
=> {"system_create_dtsi"=>"2015-09-21T01:50:40Z", "system_modified_dtsi"=>"2015-09-21T01:54:28Z", "active_fedora_model_ssi"=>"Collection", "has_model_ssim"=>["Collection"], :id=>"col-1", "object_profile_ssm"=>"{\"id\":\"col-1\",\"title\":\"Works by Edgar Allan Poe\",\"head_id\":\"col-1/members/40cee069-3ca6-4447-a531-a4f6555e8ca0\",\"tail_id\":\"col-1/members/40cee069-3ca6-4447-a531-a4f6555e8ca0\"}", "first_ssim"=>["col-1/members/40cee069-3ca6-4447-a531-a4f6555e8ca0"], "last_ssim"=>["col-1/members/40cee069-3ca6-4447-a531-a4f6555e8ca0"], "title_tesim"=>["Works by Edgar Allan Poe"], "object_ids_ssim"=>["work-1"], "member_ids_ssim"=>["work-1"], "collection_ids_ssim"=>[]}
bw.to_solr
=> {"system_create_dtsi"=>"2015-09-21T01:51:55Z", "system_modified_dtsi"=>"2015-09-21T01:54:21Z", "active_fedora_model_ssi"=>"BibliographicWork", "has_model_ssim"=>["BibliographicWork"], :id=>"work-1", "object_profile_ssm"=>"{\"id\":\"work-1\",\"title\":\"The Raven\",\"author\":\"Poe, Edgar Allan\",\"abstract\":\"A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of "forgotten lore.\",\"head_id\":null,\"tail_id\":null}", "title_tesim"=>["The Raven"], "author_tesim"=>["Poe, Edgar Allan"], "abstract_tesim"=>["A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of 'forgotten lore'."], "object_ids_ssim"=>["gfile-1"]}
bf.to_solr
=> {"system_create_dtsi"=>"2015-09-21T01:53:36Z", "system_modified_dtsi"=>"2015-09-21T01:54:21Z", "active_fedora_model_ssi"=>"BibliographicFile", "has_model_ssim"=>["BibliographicFile"], :id=>"gfile-1", "object_profile_ssm"=>"{\"id\":\"gfile-1\",\"title\":\"The Raven pdf\",\"head_id\":null,\"tail_id\":null}", "title_tesim"=>["The Raven pdf"], "object_ids_ssim"=>[]}
```

Now when you call `.to_solr` on a Collection, BibliographicWork, and BibliographicFile it returns a solr document with fields named `title_tesim`, `author_tesim`, and `abstract_tesim` that contain your title, author, and abstract values.  Those are the field names that we will add to Blacklight's queries in [[Lesson: Make Blacklight Return Search Results]].


### Step 15: Re-index objects in Solr

Now we'll call the ```update_index``` method, which republishes the Solr document using the changes we've made.

```text
col.update_index
=> {"responseHeader"=>{"status"=>0, "QTime"=>13}}
bw.update_index
=> {"responseHeader"=>{"status"=>0, "QTime"=>10}} 
bf.update_index
=> {"responseHeader"=>{"status"=>0, "QTime"=>10}} 
```

If you refresh the document result from solr ([[http://localhost:8983/solr/select?q=col-1]]) you should see that the title field has been added to the solr_document:

```xml
<arr name="title_tesim">
    <str>Works by Edgar Allan Poe</str>
</arr>
```

If you refresh the document result from solr ([[http://localhost:8983/solr/select?q=work-1]]) you should see that the index.as fields have been added to the solr_document:

```xml
<arr name="title_tesim">
    <str>The Raven</str>
</arr>
<arr name="author_tesim">
    <str>Poe, Edgar Allan</str>
</arr>
<arr name="abstract_tesim">
    <str>A lonely man tries to ease his 'sorrow for the lost Lenore', by distracting his mind with old books of "forgotten lore.</str>
</arr>
```

If you refresh the document result from solr ([[http://localhost:8983/solr/select?q=gfile-1]]) you should see that the title field has been added to the solr_document:

```xml
<arr name="title_tesim">
    <str>The Raven pdf</str>
</arr>
```

**Aside:** The strange suffixes on the field names are provided by [solrizer](http://github.com/projecthydra/solrizer). You can read about them in the [solrizer documentaton](https://github.com/projecthydra/hydra-head/wiki/Solr-Schema). In short, the **_tesim** suffix tells Solr to treat the values as _**t**ext_ in the _**e**nglish_ language that should be _**s**tored_, _**i**ndexed_ and allowed to be _**m**ultivalued_. This _tesim suffix is a useful catch-all that gets your searches working predictably with minimal fuss. As you encounter cases where you need to index your content in more nuanced ways, there are ways to change these suffixes in order to achieve different results in Solr.

#### Why don't the collection, bibliographic work, and bibliographic file show up in Blacklight?

Now your object is indexed properly, but it **won't show up in Blacklight's search results** until you've turned off access controls and added the appropriate fields to Blacklight's queries.

### Step 16: Commit your changes

Now that we've got our models working, it's a great time to commit to git:

```text
git add .
git commit -m "Add solr indexing to collection, work, and generic file models"
```

# Next Step
Go on to [[Lesson: Make Blacklight Return Search Results]] or return to the [[Dive into Hydra-Works]] page.
