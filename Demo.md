# Basic demo
* stand up a new, fresh Ubuntu VM
* manually "apt-get install" Apache
* connect to the VM with browser
* scan the host
* show the diff
* calculate and show the Ansible code
* spin up remote on Openstack/AWS
* apply the Ansible code to the remote
* connect to the remote with browser

## What does this need
* command line: scanner
    * already written, outputs raw scan results to multiple text files
* web ui: importer
    * parser code already written, want to switch to Postgres
    * all db access is via savant
* web ui: "flavor" assignment
* web ui: Ansible generator

# Next-Gen Demo
Also transition a static site