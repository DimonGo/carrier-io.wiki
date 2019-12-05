Main options:

```console
$ docker run -it getcarrier/dast:2.0 --help
usage: dusty [-h] {generate-config,git-clone,run} ...

optional arguments:
  -h, --help            show this help message and exit

commands:
  {generate-config,git-clone,run}
                        command to execute, use <command> -h to get command
                        help
    generate-config     generate sample config
    git-clone           clone remote git repository
    run                 run tests according to config
```

Generate configuration options:

```console
$ docker run -it getcarrier/dast:2.0 generate-config --help
usage: dusty generate-config [-h] [-d] [-o OUTPUT_FILE]

optional arguments:
  -h, --help            show this help message and exit
  -d, --debug           enable debug output (default: 20)
  -o OUTPUT_FILE, --output OUTPUT_FILE
                        path to output file (use '-' for stdout) (default: -)
```

Git options:

```console
$ docker run -it getcarrier/dast:2.0 git-clone --help
usage: dusty git-clone [-h] [-d] [-r SOURCE] [-t TARGET] [-b BRANCH]
                       [-l DEPTH] [-u USERNAME] [-p PASSWORD] [-k KEY]
                       [-K KEY_DATA] [--username-variable USERNAME_VARIABLE]
                       [--password-variable PASSWORD_VARIABLE]
                       [--key-variable KEY_VARIABLE]
                       [--key-data-variable KEY_DATA_VARIABLE]

optional arguments:
  -h, --help            show this help message and exit
  -d, --debug           enable debug output (default: 20)
  -r SOURCE, --repository SOURCE
                        source git repository (default: None)
  -t TARGET, --target TARGET
                        target directory (default: None)
  -b BRANCH, --branch BRANCH
                        repository branch (default: master)
  -l DEPTH, --lightweight DEPTH
                        limit clone depth (default: None)
  -u USERNAME, --username USERNAME
                        username (default: None)
  -p PASSWORD, --password PASSWORD
                        password (default: None)
  -k KEY, --key KEY     SSH key file (default: None)
  -K KEY_DATA, --key-data KEY_DATA
                        SSH key data (default: None)
  --username-variable USERNAME_VARIABLE
                        environment variable with username (default:
                        GIT_LOGIN)
  --password-variable PASSWORD_VARIABLE
                        environment variable with password (default:
                        GIT_PASSWORD)
  --key-variable KEY_VARIABLE
                        environment variable with path to SSH key (default:
                        GIT_KEY)
  --key-data-variable KEY_DATA_VARIABLE
                        environment variable with SSH key data (default:
                        GIT_KEY_DATA)
```

Run options:

```console
$ docker run -it getcarrier/dast:2.0 run --help
usage: dusty run [-h] [-d] [-e CONFIG_VARIABLE] [-c CONFIG_FILE] [-s SUITE]
                 [-l]

optional arguments:
  -h, --help            show this help message and exit
  -d, --debug           enable debug output (default: 20)
  -e CONFIG_VARIABLE, --config-variable CONFIG_VARIABLE
                        name of environment variable with config (default:
                        CARRIER_SCAN_CONFIG)
  -c CONFIG_FILE, --config-file CONFIG_FILE
                        path to config file (default: config.yaml)
  -s SUITE, --suite SUITE
                        test suite to run (default: None)
  -l, --list-suites     list available test suites (default: False)
```

***Note*** specified arguments list is also applicable to pass with getcarrier/sast:2.0 image.