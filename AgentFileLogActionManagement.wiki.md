# Agent File Log  Management



## Introduction

Depending on requirements each agent might need to perform a varied array of tasks after each log file has been sent. e.g. Send file, then delete, move etc...

The `FileLogActionManager` provides the execution of a series of configurable actions. It plugs directly into the `FileTrackerMemory` implementation via the `FileTrackerStatusListener`.

## Crash Safety

Each event received is persisted to disk, before executed. This mean that if the JVM were to crash during the action execution, on startup the same event will be replayed again.

## Action Delay

A delay can be assigned to each action in that when the file reaches a certain status e.g. DONE the action will wait before firing. If the file status has changed in the mean time e.g. READING the action will close and not run. This allows an action to wait and see if the file status is really consistent, or if its just some intermediate status.


## Actions

Actions supported
| Name | Description | class | arguments |
|:-----|:------------|:------|:----------|
| move | move a file from one directory to another | `MoveAction` | destination directory |
| delete | delete a file | `DeleteAction` | none      |
| exec | executes a OS command | `ExecAction` | program and arguments to execute |


## Configuration

Actions are configured in the `logactions` file. The property name is `filelog.action` any amount of these entries can exist.

The format is:
`<logtype> <status> <delay in seconds> <action name> <any other configuration including spaces and tabs>`


e.g. To configure moving all error status file and deleting all done files

```
* error 30 move /log/errorfiles/
* done 30 delete
```

To do the same as above but for only logs of type mylogs do:

```
mylogs error 30 move /log/errorfiles/
mylogs done 30 delete
```