# Introduction

Execution of distributed loads can be done using [Control-Tower](https://hub.docker.com/r/getcarrier/control_tower) and [Interceptor](https://hub.docker.com/r/getcarrier/interceptor) combination.

All distributes execution organised using [Celery - Distributed Task Queue](http://docs.celeryproject.org/en/latest/) with [Redis](https://redis.io) as a broker

Control-Tower is a central module responsible for execution passing command to distributed executors (Interceptors), Other words control-tower is command-line interface running in docker container.

Interceptors are managers placed on worker type of services. Interceptor is plane worker configured to run configurable amount of tasks per server (e.g. more power server has, more tasks it can handle in parallel).

**Note:** *Control-Tower require Interceptors running to function properly, as it checks for available workers before sending a task for execution.*

# Control-Tower

_Executor for distributing jobs. Suppose to be used in CI jobs_

### Configuration
Configuration options through environment variables are:
`REDIS_HOST` - Host where redis is installed 

`REDIS_PORT` - Port for redis (default: 6379)

`REDIS_USER` - User to authenticate to redis (default is empty string) 

`REDIS_PASSWORD` -  Password for redis (default is password)

`REDIS_DB` - DB for tasks. could be helpful in multi-tenancy (default is 1)

### Execution parameters
`-c` - Name of container to run the job e.g. getcarrier/dusty:latest

`-e` - Execution params for jobs e.g. 
```
       {
         'host': 'localhost',
         'port': '443', 
         'protocol': 'https'
         'project_name': 'MY_PET',
         'environment':'stag',
         'test_type': 'basic'
       }
```
`-t` - Type of a job: e.g. free-style, perfmeter, perfgun. 

`-n` - Name of a job (e.g. unique job ID, like %JOBNAME%_%JOBID%)

`-q` - Number of parallel workers to run the job

`-r` - Routing DB in redis (default is 1) used to pass different tasks to different interceptors to address Geo distributed scenarios

### Example:
```
docker run -t --rm \
       -e REDIS_HOST=localhost getcarrier/control_tower:latest \
       -c getcarrier/perfmeter:lates \
       -e '{"cmd": "-n -t /mnt/jmeter/test.jmx \
            -Jhost=localhost -JVUSERS=10 -Jinflux.port=8086 -Jtest.type=fix_load \
            -Jproject.id=test_proj -Jinflux.db=jmeter -Jcomparison_db=comparison \
            -Jenv.type=integration -Jinflux.host=localhost \
            -JDURATION=3600 -JRAMP_UP=30 -Jtest_name=dyna_med_extended_flow "}' 
       -r 1 -t free_style -q 1 -n supertestjob
```

There is an ability to execute different tests in different geo locations or with different scenarios simply repeating the parameters
 
### Distributed Example:
```
docker run -t --rm \
       -e REDIS_HOST=localhost  getcarrier/control_tower:latest \
       -c getcarrier/perfmeter:lates \
       -e '{"cmd": "-n -t /mnt/jmeter/test.jmx \
            -Jhost=localhost -JVUSERS=10 -Jinflux.port=8086 -Jtest.type=fix_load \
            -Jproject.id=test_proj -Jinflux.db=jmeter -Jcomparison_db=comparison \
            -Jenv.type=integration -Jinflux.host=localhost \
            -JDURATION=3600 -JRAMP_UP=30 -Jtest_name=dyna_med_extended_flow "}'
       -r 1 -t free_style -q 1
       -c getcarrier/perfmeter:lates \
       -e '{"cmd": "-n -t /mnt/jmeter/test.jmx \
            -Jhost=localhost -JVUSERS=10 -Jinflux.port=8086 -Jtest.type=fix_load \
            -Jproject.id=test_proj -Jinflux.db=jmeter -Jcomparison_db=comparison \
            -Jenv.type=integration -Jinflux.host=localhost \
            -JDURATION=3600 -JRAMP_UP=30 -Jtest_name=dyna_med_extended_flow "}'
        -r 3 -t free_style -q 1  
       -n supertestjob
```

# Interceptor

Task manager based on celery worker

Should be installed on any machine or VM that planned to be used as a jobs executor

### Execution

```
docker run -d --rm -v /var/run/docker.sock:/var/run/docker.sock  \
      -e CPU_CORES=$CPU_CORES -e REDIS_PASSWORD=$REDIS_PASSWORD  \
      -e REDIS_HOST=$FULLHOST \
      getcarrier/interceptor:latest
```

Interceptor need docker.sock to be mounted as it going to provision new containers on host os

`CPU_CORES` - is an amount of cores you'd like to dedicated for tasks execution

`REDIS_HOST` - address of your redis service (just a name or IP, w/o port) localhost is default
 
`REDIS_PORT` - port of your redis service. 6379 is default

`REDIS_USER` - is a username to your Redis server. empty string is default

`REDIS_PASSWORD` - is a password to your Redis server. password is default

`REDIS_DB` - DB for tasks. could be helpful in multi-tenancy (default is 1)


It require redis to be running somewhere.
simple container can be used for that
```
docker run -d -p 6379:6379 --name carrier-redis \
	   redis:5.0.2 redis-server --requirepass $REDIS_PASSWORD
```
