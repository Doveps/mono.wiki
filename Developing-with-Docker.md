# Basics
Here is how you should be running and testing your code. You will be testing in Travis using only Docker and docker-compose. However locally you will be developing from a Python virtualenv.

# Local Development
Start in the `mono` directory.

## Clean environment
```bash
docker-compose down
```

## Set up DB
You must update your db container to expose the Postgres port.
* Edit `docker-compose.yml`
* Find the `ports ... 5432:5432` lines (lines 17-18 in the file)
* Un-comment the lines

```bash
docker-compose build db
docker-compose up -d db
```

### Viewing db output
Since we started with `-d`, we didn't see all the nice logs. No problem, we can still view them:
```
docker-compose logs db
```

### Handling DB error
If you see a message like:
```
ERROR: for mono_db_1  Cannot start service db: driver failed programming external connectivity on endpoint mono_db_1 (bb18c09e9334d94c737b012181d498ec2febc023472fff0080ee97a2d95ca736): Error starting userland proxy: listen tcp 0.0.0.0:5432: bind: address already in use
```

This means you already have PostgreSQL running. It's saying port 5432 is in use. You have to shut down your running PostgreSQL so that the container PostgreSQL can start.

On Ubuntu, this could be as simple as `/etc/init.d/postgresql stop`. It depends on how you installed PostgreSQL.

### Exploring DB from command line
The easiest way to use the command line client is from directly in the db container. Use the `postgres` user:
```
docker exec -it mono_db_1 psql -U postgres
```

If you have the the postgres command line client installed, you can also use that with host name `localhost`.

Here is an example of connecting, showing the databases, connecting to a database, showing tables, and viewing rows:
```
postgres=# \l
                                 List of databases
   Name    |  Owner   | Encoding |  Collate   |   Ctype    |   Access privileges
-----------+----------+----------+------------+------------+-----------------------
 doveps    | postgres | UTF8     | en_US.utf8 | en_US.utf8 |
 postgres  | postgres | UTF8     | en_US.utf8 | en_US.utf8 |
 template0 | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
           |          |          |            |            | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
           |          |          |            |            | postgres=CTc/postgres
(4 rows)

postgres=# \c doveps
You are now connected to database "doveps" as user "postgres".
doveps=# \dt
              List of relations
 Schema |      Name       | Type  |  Owner
--------+-----------------+-------+----------
 public | debs            | table | postgres
 public | debs2           | table | postgres
 public | groups          | table | postgres
 public | groups2         | table | postgres
 public | knowledge       | table | postgres
 public | knowledgedebs   | table | postgres
 public | knowledgegroups | table | postgres
 public | knowledgeshadow | table | postgres
 public | knowledgeusers  | table | postgres
 public | scan            | table | postgres
 public | scandebs        | table | postgres
 public | scangroups      | table | postgres
 public | scanshadow      | table | postgres
 public | scanusers       | table | postgres
 public | shadow          | table | postgres
 public | shadow2         | table | postgres
 public | users           | table | postgres
 public | users2          | table | postgres
(18 rows)

doveps=# select * from users;
 id | username | password | uid | gid | description | user_path | shell
----+----------+----------+-----+-----+-------------+-----------+-------
(0 rows)
```

## Set up virtualenv

```bash
mkvirtualenv savant

# if you haven't installed virtualenvwrapper, you will have to use virtualenv instead:
# virtualenv ~/savant_venv
# source ~/savant_venv/bin/activate

python --version 2>&1 | cut -d . -f 1-2
# Make sure this is 2.7! We don't support 3 yet

cd savant
pip install -r requirements.txt
pip install -r ../bassist/requirements.txt
pip install -e .
pip install -e ../bassist/.

cd ..
```

## Configure db
You should still be in the `mono` directory
```bash
cp db_config_docker.json db_config.json
```

* edit `db_config.json`
* look for the `"host"` line
* change the `db` value
    * on Linux: change this to `localhost`
    * on other systems with `docker-machine`: run `docker-machine ip`, and change this to that command's output

## Start savant
```bash
cd savant
python run.py
```

## Develop
You can now develop using the normal edit, reload, and test cycle.

To test, run `python tests/test_basic.py`.

Make sure you do **NOT** commit the `ports` change in `docker-compose.yml`. This will break the Travis tests.

# Testing Like Travis
This is **OPTIONAL**. If you `git commit` and `git push`, Travis will test this for you. That may take longer though.

## Clean
When Travis starts a new build/test, it has access only to files that are committed to the git branch. That means when you create or change files locally without running `git add` on them, Travis won't have them. This might make Travis build savant differently than you did locally!

* To see what you haven't committed: `git status`.
* Decide what you want Travis to include, and `git add`/`git commit` it.
* To temporarily move your local changes out of the way: `git stash -a`.

## Verify Docker
Ensure you have **exited** `python run.py`. You will start savant with Docker instead.
```bash
docker-compose down
docker-compose build savant
docker-compose up -d
```

## Testing
```bash
docker exec mono_savant_1 python tests/test_basic.py
```
