# Proccess IDs
Manage process launched by bot. PID meaning process id.

## Usage
```
node pid                  list all process running (pid + job + options)
node pid kill <pid>       kill given process id
node pid kill all         kill all process running
node pid <bot>            list all process running for a specific bot (pid + job + options)
node pid kill all <bot>   kill all process running for a specific bot
```

## Options
| Argument | Description     |
| ---------| :---------------|
| pid      | process id      |
| bot      | name of the bot |