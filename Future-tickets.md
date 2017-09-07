# Things we need to fix

## Sep 6
* dial back home whenever we apply a config
    * can be as simple as just an email, to start with, or Slack

## Aug 27
Ref: demo https://youtu.be/OTnCkZGGW3k
* import multiple files at once
* compare multiple files at once
* make it much faster

## Jul
Ref: mono/pull/17/files
* deprecate all code in bassist; that logic needs to move to savant and be accessible via API instead
    * first example is bassist/bassist/parser/log_file/debs_stdout.py
    * check all bassist files after that and move them
* unit tests for all api calls, automatically tested via Travis CI
* fix double import on comparison table
    * https://www.youtube.com/watch?v=zZ8V6JZRCH8&t=948s
* upload scan results via API, instead of reading them from disk
    * example savant/app/comparison.py, line 10
* remove all other references to "/home/josiah" left over from PR 17
* rework videos to support thumbnails
* read postgres connection details from a config, instead of hard-coding
    * example savant/app/run_sql.py, line 6
* add lint/style/PEP80 checkers, automatically tested via Travis CI
* refactor very similar code
    * savant/app/record.py
* set up an ORM to generate boilerplate SQL and associated Python
    * savant/app/store_data.py
* test coverage reports via Travis CI