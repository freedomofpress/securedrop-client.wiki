# How the project is organized

| Directory structure                | Description                          |
| :--------------------------------- | :----------------------------------- |
| ├── **alembic**                    | database migration for SQLAlchemy    |
| │   └── **versions**               | database migrations                  |
| ├── changelog.md                   | list of changes for each release     |
| ├── CODE_OF_CONDUCT.md             | community code of conduct            |
| ├── create_dev_data.py             | creates local db and config for test |
| ├── **files**                      | files to create qubes-client exe     |
| ├── LICENSE                        | license file                         |
| ├── Makefile                       | build automation                     |
| ├── MANIFEST.in                    | files to include in sdist            |
| ├── pyproject.toml                 | code formatting configuration        |
| ├── **requirements**               | list of dependencies to pip install  |
| ├── run.sh                         | script to run the client for test    |
| ├── **securedrop_client**          | client application code              |
| │   ├── **api_jobs**               | queue jobs that make api requests    |
| │   ├── app.py                     | creates & configures the application |
| │   ├── config.py                  | creates config file in homedir       |
| │   ├── crypto.py                  | decrypts messages, encrypts replies  |
| │   ├── db.py                      | sqlalchemy models                    |
| │   ├── export.py                  | exports files to qubes sd-devices vm |
| │   ├── **gui**                    | gui for the application              |
| │   ├── __init__.py                | TK                                   |
| │   ├── logic.py                   | TK                                   |
| │   ├── __main__.py                | TK                                   |
| │   ├── queue.py                   | TK                                   |
| │   └── **resources**              | TK                                   |
| │       ├── **css**                | css files used to style the gui      |
| │       ├── **fonts**              | TK                                   |
| │       └── **images**             | TK                                   |
| ├── setup.cfg                      | TK                                   |
| ├── setup.py                       | TK                                   |
| ├── svs.sqlite                     | TK                                   |
| ├── test-functional.sh             | TK                                   |
| └── **tests**                      | TK                                   |
|     ├── **api_jobs**               | TK                                   |
|     ├── **files**                  | TK                                   |
|     ├── **functional**             | TK                                   |
|     │   └── **cassettes**          | TK                                   |
|     ├── **gui**                    | TK                                   |
|     └── **integration**            | TK                                   |
