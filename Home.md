We are pushing toward a reliable, demo-able system.

# Current Development
Savant manages *all* database access via Flask API endpoints. It also has the intelligence about how an OS has changed, and how to turn those changes into Ansible.

Scanner will be deprecated by something better (see "Diplomat" below). However, rewriting scanner is a big task so we will stick with scanner for the short term.

To get to our demo target, we will first focus on rewriting Savant in Postgres, while using the old scanner + bassist code as input. For scanner/bassist, changes should serve as a usable bridge into the new Savant, and otherwise be treated as throwaway code. 

# Savant-web
We will at first rely only on our API, and postpone implementing a web-browser-friendly front end. However when we are ready, we will revisit this via savant-web. Savant-web will be a NodeJS based application, which talks to Savant using the Savant API.

# Diplomat (LATER)
Scanner + bassist are replaced by diplomat. 

This will be a much smarter scanner: connect to a system, do a very small scan, then talk to Savant, then do additional targeted scans as needed. This becomes the equivalent of a human poking around an OS to see what’s on it.
