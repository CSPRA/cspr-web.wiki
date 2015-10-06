#### Base URL = http://cspr-web-dev.elasticbeanstalk.com
#### User Registration
**POST /adminRegister**

* Request

```
{
    "email" : "susmita.horrow@gmail.com",
    "password" : "password",
    "username" : "susmita"
}
```

* Response 
```
{
   "data":  
      {
        "id" : 4,
        "token" :
 "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjQsImlzcyI6Imh0dHA6XC9cL2NzcHItd2ViLWRldi5lbGFzdGljYmVhbnN0YWxrLmNvbVwvYWRtaW5SZWdpc3RlciIsImlhdCI6IjE0NDQxMDAxMjkiLCJleHAiOiIxNDQ0MTAzNzI5IiwibmJmIjoiMTQ0NDEwMDEyOSIsImp0aSI6ImM1ZTRlNDkwMTgyOWQ2OWEzMTI4MzA0NTcwNWRmOGNmIn0.70jiU0OtdyIoThCLozp1l_IqRAGygqdNT_oXorwCnVg"
      }
}
```
**POST /volunteer/register**

* Request

```
{
    "email" : "abc@gmail.com",
    "password" : "password",
    "username":"abc",
    "contactNumber":"123456",
    "firstname":"abc",
    "lastname":"xyz"
}
```

* Response 
```
{
   "data":  
      {
        "id" : 5,
        "token" :
 "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjQsImlzcyI6Imh0dHA6XC9cL2NzcHItd2ViLWRldi5lbGFzdGljYmVhbnN0YWxrLmNvbVwvYWRtaW5SZWdpc3RlciIsImlhdCI6IjE0NDQxMDAxMjkiLCJleHAiOiIxNDQ0MTAzNzI5IiwibmJmIjoiMTQ0NDEwMDEyOSIsImp0aSI6ImM1ZTRlNDkwMTgyOWQ2OWEzMTI4MzA0NTcwNWRmOGNmIn0.70jiU0OtdyIoThCLozp1l_IqRAGygqdNT_oXorwCnVg"
      }
}
```
**POST /doctor/register**

* Request

```
{
    "email" : "staff@gmail.com",
    "password" : "password",
    "username":"staff1",
    "contactNumber":"123456",
    "firstname":"abc",
    "lastname":"xyz"
}
```
* Response

```
{
 "data":  
  { 
   "id ":6,
   "token":
"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjYsImlzcyI6Imh0dHA6XC9cL2NzcHItd2ViLWRldi5lbGFzdGljYmVhbnN0YWxrLmNvbVwvZG9jdG9yXC9yZWdpc3RlciIsImlhdCI6IjE0NDQxMTE0NzUiLCJleHAiOiIxNDQ0MTE1MDc1IiwibmJmIjoiMTQ0NDExMTQ3NSIsImp0aSI6ImMzNDc2MDJhYTkzNTAwODcwOTlkNDMxNTYxODliNDFhIn0.OZewJKmEiWM83X56sKtx7scJp6eJc7txP52K717W3T0"  }
}
```
**POST /staff/register**

* Request
```
{
    "email" : "doctor@gmail.com",
    "password" : "password",
    "username":"doctor1",
    "contactNumber":"123456",
    "firstname":"abc",
    "lastname":"xyz"
}
```

* Response

```
{
 "data":  
  { 
   "id ":7,
   "token":
"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjYsImlzcyI6Imh0dHA6XC9cL2NzcHItd2ViLWRldi5lbGFzdGljYmVhbnN0YWxrLmNvbVwvZG9jdG9yXC9yZWdpc3RlciIsImlhdCI6IjE0NDQxMTE0NzUiLCJleHAiOiIxNDQ0MTE1MDc1IiwibmJmIjoiMTQ0NDExMTQ3NSIsImp0aSI6ImMzNDc2MDJhYTkzNTAwODcwOTlkNDMxNTYxODliNDFhIn0.OZewJKmEiWM83X56sKtx7scJp6eJc7txP52K717W3T0"  }
}
```
## Login
1. POST /adminLogin
  * Request 
``
2. POST /volunteer/login
3. POST /doctor/login
4. POST /staff/login

## Patient Registration
