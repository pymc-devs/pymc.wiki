The goal of this page is to structure and coordinate UX/UI related tasks within the GSoD project.

## Done
* Add links to the respective source code in API reference docs
* Fix the search bar
* Automatic table of contents for every page, and also for every section

## Infrastructure set but yet to do
* Glossary. Supported natively by sphinx, now with myst we can link to terms in the glossary from rst, markdown or jupyter notebook files.
* Remove information that is not relevant enough
  * In addition to the note/warning/info admonitions supported by nbsphinx, we can now also use seealso directives to link to other docs
  * We can use intersphinx also from within notebook to link to any function, class or method of any library whose docs are sphinx generated
  * We can also use dropdown menus thanks to sphinx-panels
* Use tags.
  * Tags can be set as page metadata (again, thanks to myst we can do that in rst, md or ipynb) so that the sphinx extension ablog generates the pages for each tag
  * We can actually use both tags and categories if desired
  * See https://smartinference.slack.com/archives/C5AM8FF5L/p1623461833101700 and https://github.com/pymc-devs/pymc-examples/tree/sphinx-build for an ugly proof of concept

## Possible but yet to set up and do
* Add a copy button to code cells: https://github.com/executablebooks/sphinx-copybutton 

## Feasibility still unclear
* Versioned docs, rtd?
* Build examples+tutorials and rest of docs independently?
