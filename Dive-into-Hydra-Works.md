
***

![warning](https://raw.githubusercontent.com/wiki/projecthydra-labs/hydra-works/images/warning.jpg) **WARNING:** This tutorial was known to work with the code base of hydra:works and hydra:pcdm at the time of Hydra Connect 2015.  There have been changes to the code base since that time that broke parts of the tutorial.  Hopefully, the tutorial will be updated soon to get it back functional.  But as hydra:works and lower components of the stack evolve, the tutorial may break again.  Send a note to hydra-tech when you find it broken.  I watch hydra-tech and update the tutorial as time allows.

***

This tutorial is tested to work with [projecthydra/hydra](https://github.com/projecthydra/hydra/tree/pcdm) branch pcdm
_Please update this wiki to reflect any other versions that have been tested._

# Prerequisites

This tutorial assumes that you have some basic familiarity with Ruby and Rails.  If you are new to Rails, we recommend going through the [RailsBridge Tutorial](http://curriculum.railsbridge.org/intro-to-rails/) first.

A fun way to learn about the basic Rails syntax and patterns is the [Rails for Zombies](http://railsforzombies.org/) tutorial.

The tutorial also mentions using [Ruby Version Manager](http://rvm.io), a.k.a RVM.  Before starting this tutorial, visit the [RVM website](http://rvm.io/) to learn about how that tool is used.  RVM is not required in order to do the tutorial, but you will probably find it useful.

# System Requirements
Your system should have the following installed to successfully complete this tutorial:
+ [Ruby](http://www.ruby-lang.org/en/) >= 2.1
+ [Rubygems](http://rubygems.org/) >= 2.2.3
+ [Rails](http://rubyonrails.org/)  ~> 4.2
+ [git](http://git-scm.com/)
+ [Java](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) Development Kit >= 8  

> *Note:* these requirements are specific to this tutorial, please check the Hydra README.md for additional version compatibility information.

# Goals
* Create a working Hydra Head
* Get development instances of Solr & Fedora installed and running
* Start & Stop the development instance of the Application
* Define Models for Content to put into your Hydra Head (in this case Bibliographic Works and Pages)
* Use your Models to Create objects in Fedora and Solr
* See where content is persisted in Fedora and indexed in Solr
* Modify how metadata is indexed in Solr
* Start Using Git to Track Code Changes

# Steps/Lessons
1. [[Lesson: Generate a Rails Application]]
1. [[Lesson: Add the Hydra Dependencies]]
1. [[Lesson: Install hydra-jetty]]
1. [[Lesson: Start the Application & Search for Results]]
1. [[Lesson: Build models with Hydra-Works]]
1. [[Lesson: Make Blacklight Return Search Results]]

## Bonus
You've completed the main tutorial, the following lessons can be completed in any order based on your interests:  

1. [[Lesson: Adding pages to a bibliographic work]]  
1. [[Lesson: Adding attached files]]
1. [[Lesson: Generate Rails Scaffolding for Creating and Editing]]

# Next Steps
You've finished the initial Hydra tutorial and learned about setting up the basic hydra framework and building basic data models with Hydra-Works provided in a default hydra install.  There is still lots more to learn.  At this point, you can explore the ideas in this tutorial further by spending some time building out your models to support more complex metadata, further customizing your application views, and/or adding tests to make your applications more robust and easy to maintain.

There are additional tutorials for Hydra without Hydra-Works that have not yet been tested with Hydra-Works.  See the Bonus and Nest Steps tutorials at [Hydra wiki - Dive into Hydra](https://github.com/projecthydra/hydra/wiki/Dive-into-Hydra)
- Even though the information there is not specific to Hydra, [Getting Started with Rails](http://guides.rubyonrails.org/getting_started.html) is a great place to learn more about Model, View, and Controller conventions within Rails that can be applied to building your own Hydra-based repository.

You should also say hello on the [hydra-tech mailing list](https://groups.google.com/forum/?fromgroups#!forum/hydra-tech) and let us know what you're using Hydra for.  
  
Check out the Hydra Project Website at [http://projecthydra.org](http://projecthydra.org)  

![Project Hydra Logo](https://github.com/uvalib/libra-oa/raw/a6564a9e5c13b7873dc883367f5e307bf715d6cf/public/images/powered_by_hydra.png)