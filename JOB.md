# Job
Launch Job (dedicated task). It will create a pid file.

## Usage
```
node job <application> <job_name> [options]   launch job given
```

## Global Options
| Argument                        | Description                                    |
| ------------------------------- | :----------------------------------------------|
| -a OR --app ```<app_name>```    | use specific app by using name defined in conf |
| -u OR --user ```<user_name>```  | use specific user access_token                 |
| -o OR --output ```<filepath>``` | save the output in a file                      |

## Options
| Argument      | Description                                    |
| ------------- | :----------------------------------------------|
| application   | use specific application network               |
| job_name      | job file to load (see informations below)      |
| options       | different depending on job                     |

## Informations
* Job name is filename without .js.  
* Folder scan priority is private_jobs then jobs.  
* If you show help when you give application and job argument it will retreive the help of the job if found.  