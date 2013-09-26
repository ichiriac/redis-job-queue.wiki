The configuration is a [JSON document](http://en.wikipedia.org/wiki/JavaScript_Object_Notation) and this page describes the structure of the document.

You can find a sample configuration at [`./config.json`](/ichiriac/redis-job-queue/blob/master/config.json)

# The main structure 

The document is an object with key / values, each value containing an configuration part :

```json
{
     "pid":     "/var/run/rjq.pid"
    ,"log":     "/var/log/rjq.log"
    ,"stats":   "/var/log/rjq.stats"
    ,"server": {
        ...
    }
    ,"jobs": [
        ...
    ]
}
```

## PID

Defines the PID filename used by the daemon to communicate avoid running twice. If this parameter is not defined, you will only can start RJQ in CLI mode.

## LOG

Defines the log output file. If the property is not defined (or is empty) the daemon will not output logs.

## STATS

Defines the file that will contains some statistics output. This stats will be refreshed every 10sec, with a JSON formatting :

Sample :
```json
{
    "init": timestamp from the start of daemon,
    "start": timestamp from the last (re)start,
    "memory": size in bytes,
    "counters": {
        "workers": total number of workers,
        "queue": actual size of the queue,
        "done": number of complete jobs,
        "fail": number of fail jobs,
        "errors": number of errors
   }
```

## SERVER

This parameters defines the Redis connection arguments. If it's not defined RJQ will die. If Redis is not ready, or the connection have an problem, RJQ will wait and retry every 10 sec.

Sample :
```json
{
   ...
    ,"server": {
        "dsn":  "tcp://127.0.0.1:6379"
        ,"db":  0
        ,"pwd": null
    }
   ...
}
```

## JOBS

This is the best part of the configuration :) - you can define here what & how to work. This key is an array of objects, each one defining a job configuration.

The structure of a job is the following :
```json
{
    ...
    "jobs": [
        ...
        ,{
            "task": "nameOfTask"
            ,"file": "your-bootstrap.php"
            ,"workers": 8
        }
        ...
    ]
    ...
}
```

The name of the task corresponds to the name of the queue (lowercase) and the name of a function that will be executed to perform the job.

The specified file is a bootstrap included by the worker that will load the task function and the right environment for your task. The file path can be absolute, or relative to the json file.

The number of workers is the maximal value, if a worker is inactive during 60sec, it will be killed. The system will automatically allocate the right number of workers depending the job queue.

NOTE : This syntax will be changed or simplified to enable to create generic queues and use the class auto-loading.