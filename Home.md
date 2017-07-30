Welcome to the mono wiki!
=======
# The Prototype

To start with here is a big picture view of the system from the prototype (that is, Git “master” branch):

Scanner does a brute force scan of everything about a system, and saves it off for later.

Bassist knows how to read scanner results, and import them into the database.

Savant is the backbone of the system. It knows how to talk to the database. It also knows how to use the information in the database to find out how an OS has changed after it was installed. With the right user intervention, it also knows how to turn those changes into Ansible.

Savant-web lets the user manually assign changes to sets. The change sets allow Savant to write Ansible.

# Iteration 2

The above is OK as a prototype. Here are some ideas for improving it (that is, Git “postgres” branch):

## Savant
Savant takes over *all* database access. It provides API endpoints, as well as python libraries. It also continues to be able to find out how an OS has changed, and how to turn those changes into Ansible.

Scanner is deprecated by something better (see below). However, rewriting scanner is a big task. 

To keep iteration 2 manageable, we will first focus on rewriting Savant in Postgres, while using the old scanner + bassist code as input. For scanner/bassist, changes should serve as a usable bridge into the new Savant, and otherwise be treated as throwaway code. 

## Diplomat
Scanner + bassist are replaced by diplomat. 

This will be a much smarter scanner: connect to a system, do a very small scan, then talk to Savant, then do additional targeted scans as needed. This becomes the equivalent of a human poking around an OS to see what’s on it.

## Savant-web
Savant-web becomes a NodeJS based application only. We use it to talk to Savant using the Savant API.
