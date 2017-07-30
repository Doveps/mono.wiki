# Basic demo
* stand up a new, fresh Ubuntu VM
* manually "apt-get install" something
* scan the host
* show the diff
* calculate and show the Ansible change

## What does this need
* command line: scanner
    * already written, outputs raw scan results to multiple text files
* web ui: importer
    * parser code already written, want to switch to Postgres
    * all db access is via savant
* web ui: "flavor" assignment
* web ui: Ansible generator
