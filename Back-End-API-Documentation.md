# API Documentation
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
|1|getallusers|Fetches all type of users|* utype -- The type of user (parent, teacher, administrator)| * userid -- <br/> * username -- The unique name used to login <br/> * surname -- <br/> * othernames -- <br/> * emailaddress -- <br/> * phonenumber --  <br/> * dob -- <br/> *gender -- <br/> * locale -- the user's default language <br/> * onidle -- what to do for this user when timed out <br/> * position -- for administrive staff only | 
|2|createuser| Creates a new user | * utype -- The user's type (parent, admin, teacher) <br/> * username -- used for login <br/> * surname -- The user's first name <br/> * othernames -- The user's middle and last name <br/> * emailaddress -- <br/> * phonenumber -- <br/> * gender -- <br/> * dob -- The date of birth <br/> * pob -- The place of birth <br/> * onidle -- <br/> * localee -- The default language  <br/> * position -- For administrator only | Same as getusers |  
|3|modifyuser| Modifies certain information about a user | *userid -- The user's id <br/> * Same info as createuser | Same as getusers | Not all info are can be modified |
|4|getuserroles| Gets the set of roles for a user | * userid -- | * roleid -- The role id <br/> * rname -- The role's name <br/> * descrip -- A description of the role |
|4|getallroles| Get's all roles | | Same as getuserroles|