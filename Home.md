virtualenvwrapper:
- Currently virtualenvwrapper doesn't automatically switch to the virtualenv directory after activating it with "workon", but it's possible by adding a "cd <virtualenv_dir>" command into the <virtual_env_dir>/bin/postactivate file. Ref: http://stackoverflow.com/a/12121077

yolk3k:
- A CLI tool to look up all versions of the packages available from PyPI, ie. by running "yolk -V django"

postgres DB name:
- deal_hunter_db