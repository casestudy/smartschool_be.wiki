: # API Documentation :
## Notes
1. Every operation takes the parameter _**connid**_ and the _**locale**_
2. The result string is always a json which either succeeded or failed.
> 2.1. If it failed the structure will be of the form _**{"error": {"proc":"procedure_name", "code":"code","msg":"error_message"}}**_
> > * proc: is the procedure that triggered the api
> > * code: is the error code indicating the nature of the error
> > * msg: is the exact error message where the proc failed
> 2.2. If it succeeds then the structure will be of the form _**{"error": false, "result": {"status":200, "value": []}}**_
> > * error: false means no error occurred
> > * result: is the output of the operation
> > > * status: is the http status of the request
> > > * Value: is a json array containing some key values (these are described below)
> > * result can sometimes contain other attributes other than value

3. ## API calls
|SN|Operation|Description|Parameters|Results|Comment|
|---|---|---|---|---|---|