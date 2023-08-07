```
#!/bin/bash

SSH_HOST=$1
DB_NAME=$2
if [[ -z "$SSH_HOST" || -z "$DB_NAME" ]]
then
    echo "$(which $0) [SSH_HOST] [DB_NAME]"
else
    time=$(date '+%Y%m%d%H%M%S');
    ssh $SSH_HOST "mysqldump $DB_NAME" > ~/Desktop/${DB_NAME}_${time}.sql
fi
```