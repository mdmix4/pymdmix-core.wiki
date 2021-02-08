this is based in pyMDMix.

we must define data structures and how to access and store information.

the idea is to create a plug-in-like system to be able to create an easily expansible architecture.

each plug-in will have it's own data types, actions, parsers, and default configuration.

one of the most basic 'plug-ins' will be *project*

The old mdmix would provide functionality through this commands:

* create
    * project
    * replica
    * solvents
    * template
* info
    * project
    * solvents
* add
    * system
    * replicas
    * group
* remove
    * (?) removes a group or something
* queue
    * list
    * write
* plot
    * ambermd
    * rmsd
* analyze
    * density
    * residence
    * align
    * energy
    * hotspots
* tools
    * getvalues
    * diffgrids
    * sumgrids
    * trim
    * projecttemplate
    * extendsim

new interface will probably look like this:

* CRUD-like modules:
    * create
    * info
    * remove
    * list

* project (CRUD-like)
* solvent (CRUD-like)
* system (CRUD-like)
* replica (CRUD-like)
* template (CRUD-like)

plug-ins should be (probably/mostly) nouns, not verbs (i.e: project create vs create project)

each plugin should be able to parse a section with its name from a yaml file, as well as provide the default values for it.