# Basics
Here is how you should be running and testing your code. Doing this in Docker ensures everyone can run it in the same way, and that we are testing the same way that Travis tests.
```bash
cd mono
docker-compose up -d
# hack
# unfortunately, we have to rebuild, normally you would use volumes
# example https://blog.docker.com/2016/07/live-debugging-docker/
# need to get this working!
docker-compose down savant
docker-compose build savant
# run tests
```