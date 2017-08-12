# The Prototype

The big picture view of the prototype (that is, Git “prototype” release):

Scanner does a brute force scan of everything about a system, and saves it off for later.

Bassist knows how to read scanner results, and import them into the database.

Savant is the backbone of the system. It knows how to talk to the database. It also knows how to use the information in the database to find out how an OS has changed after it was installed. With the right user intervention, it also knows how to turn those changes into Ansible.

Savant-web lets the user manually assign changes to sets. The change sets allow Savant to write Ansible.

# OLD!

We have moved onwards; see the wiki Home page for newest info.