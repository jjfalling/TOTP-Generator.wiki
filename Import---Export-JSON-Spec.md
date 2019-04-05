The format for the JSON file for the import/export features is rather simple. The name of the service is the dict key and there is a "code": "your secret" keypair. For example:
```
{
   "my github account" : {
      "code" : "my github secret code"
   },
   "some other service" : {
      "code" : "secret code for another service"
   }
}
```