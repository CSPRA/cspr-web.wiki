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
   "id ":6,
   "token":
"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjYsImlzcyI6Imh0dHA6XC9cL2NzcHItd2ViLWRldi5lbGFzdGljYmVhbnN0YWxrLmNvbVwvZG9jdG9yXC9yZWdpc3RlciIsImlhdCI6IjE0NDQxMTE0NzUiLCJleHAiOiIxNDQ0MTE1MDc1IiwibmJmIjoiMTQ0NDExMTQ3NSIsImp0aSI6ImMzNDc2MDJhYTkzNTAwODcwOTlkNDMxNTYxODliNDFhIn0.OZewJKmEiWM83X56sKtx7scJp6eJc7txP52K717W3T0"  }
}
```
**POST /staff/register**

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
   "id ":7,
   "token":
"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjYsImlzcyI6Imh0dHA6XC9cL2NzcHItd2ViLWRldi5lbGFzdGljYmVhbnN0YWxrLmNvbVwvZG9jdG9yXC9yZWdpc3RlciIsImlhdCI6IjE0NDQxMTE0NzUiLCJleHAiOiIxNDQ0MTE1MDc1IiwibmJmIjoiMTQ0NDExMTQ3NSIsImp0aSI6ImMzNDc2MDJhYTkzNTAwODcwOTlkNDMxNTYxODliNDFhIn0.OZewJKmEiWM83X56sKtx7scJp6eJc7txP52K717W3T0"  }
}
```
#### User Login

**POST /adminLogin**

* Request 

```
{
    "email" : "susmita.horrow@gmail.com",
    "password" : "password"
}
```
* Response

```
{
"user":
 {
  "id":9,
  "username":"susmita",
  "email":"susmita.horrow@gmail.com",
  "role":"admin",
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjksImlzcyI6Imh0dHA6XC9cL2xvY2FsaG9zdDo4ODg4XC9hZG1pbkxvZ2luIiwiaWF0IjoiMTQ0NDExNDczNSIsImV4cCI6IjE0NDQxMTgzMzUiLCJuYmYiOiIxNDQ0MTE0NzM1IiwianRpIjoiZTc0OTFjYzA1MjkzY2Q5ZDM1NzI4Mzk2YTRhZjk3ZjgifQ.cHBVtrGHl20KBoo-mbJ_0HsjdSJjPvS3OcuxYOEmLy8"
 }
}
```

**POST /volunteer/login**

* Request

```
{
    "email" : "abc@gmail.com",
    "password" : "password"
}
```

* Response

```
{
  "user": 
   {
     "id":13,
     "username":"abc",
     "email":"abc@gmail.com",
     "role":"volunteer",
     "firstname":"abc",
     "lastname":"xyz",
     "contactNumber":"123456",
     "isVerified":0,
     "token":
"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEzLCJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODg4OFwvdm9sdW50ZWVyXC9sb2dpbiIsImlhdCI6IjE0NDQxMTQ4OTgiLCJleHAiOiIxNDQ0MTE4NDk4IiwibmJmIjoiMTQ0NDExNDg5OCIsImp0aSI6ImZlNmVmMmU3YjJmY2JlYmRiMTFiODBmZjViZDNhNmNiIn0.Rh_Q9Y2Fm01h-OtBQRddJ9foz_0z7lVyi0fwFlLBgEI"
   }
 }
```
**POST /doctor/login**

* Request

```
{
    "email" : "doctor@gmail.com",
    "password" : "password"
}
```

* Response

```
{
  "user":
   {
     "id":14,
     "username":"doctor1",
     "email":"doctor@gmail.com",
     "firstname":"abc",
     "lastname":"xyz",
     "contactNumber":"123456",
     "isVerified":0,
     "token":
"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjE0LCJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODg4OFwvZG9jdG9yXC9sb2dpbiIsImlhdCI6IjE0NDQxMTUwODkiLCJleHAiOiIxNDQ0MTE4Njg5IiwibmJmIjoiMTQ0NDExNTA4OSIsImp0aSI6IjYxNDAyOTVmYzhmNmNjN2NjNzI5NWI3MjgzNDcwZDQ2In0.igel5crZTmHKIc2xTtGDl-TCOF90_Z0TEiK26Izp6Xk"
  }
}
```
**POST /staff/login**

* Request

```
{
    "email" : "staff@gmail.com",
    "password" : "password",
}

```
* Response

```
{
  "user":
    {
     "id":2,
     "username":"staff1",
     "email":"staff@gmail.com",
     "firstname":"abc",
     "lastname":"xyz",
     "contactNumber":"123456",
     "isVerified":0,
     "token":
"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjIsImlzcyI6Imh0dHA6XC9cL2xvY2FsaG9zdDo4MDgwXC9zdGFmZlwvbG9naW4iLCJpYXQiOiIxNDQ0MTE3NDQxIiwiZXhwIjoiMTQ0NDEyMTA0MSIsIm5iZiI6IjE0NDQxMTc0NDEiLCJqdGkiOiJlODhjMDNmMmUwMjBkYzlhYjY2MTc0YmMwMjMzMTFjOCJ9.WR0xeZTts9yVaXpT5zE_2tVlS4Du9QbyunnNvqnCojw"
   }
}
```

