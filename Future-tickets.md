# Things we need to fix

## mono/pull/17/files
* deprecate all code in bassist; that logic needs to move to savant and be accessible via API instead
    * first example is bassist/bassist/parser/log_file/debs_stdout.py; check all bassist files after that and move them
* unit tests for all api calls, automatically tested via Travis CI
* upload scan results via API, instead of reading them from disk
    * example savant/app/comparison.py, line 10
* read postgres connection details from a config, instead of hard-coding
    * example savant/app/run_sql.py, line 6
* add lint/style/PEP80 checkers, automatically tested via Travis CI
* refactor very similar code
    * savant/app/record.py
* test coverage reports via Travis CI