Here are some example `curl` commands for savant:

Flavor creation:

`curl -F "files[]=@savant/tests/Scanner_Files/33.33.33.50/find_debs_stdout.log" -F "files[]=@savant/tests/Scanner_Files/33.33.33.50/find_groups_stdout.log" -F "files[]=@savant/tests/Scanner_Files/33.33.33.50/find_shadow_stdout.log" -F "files[]=@savant/tests/Scanner_Files/33.33.33.50/find_users_stdout.log" http://127.0.0.1:5000/doveps/api/flavor/create/`



Comparison:
`curl -F "files[]=@savant/tests/Scanner_Files/33.33.33.51/find_debs_stdout.log" -F "files[]=@savant/tests/Scanner_Files/33.33.33.51/find_groups_stdout.log" -F "files[]=@savant/tests/Scanner_Files/33.33.33.51/find_shadow_stdout.log" -F "files[]=@savant/tests/Scanner_Files/33.33.33.51/find_users_stdout.log" http://127.0.0.1:5000/doveps/api/flavor/compare/`
