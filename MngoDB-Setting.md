1. maxConns (for example 3000)
```
Mac OS : 
    Step 1. adding "maxConns=3000" to file 'mongodb.conf'
    Step 2. running cmd "$ ulimit -n 4000 && mongod" (the number in cmd must over than number in step1, here 4000 > 3000)
    Step 3. restart mongodb, link it and use cmd "db.serverStatus().connections;" review result (following 3000=156+2844):
            { "current" : 156, "available" : 2844, "totalCreated" : NumberLong(582) }
```
