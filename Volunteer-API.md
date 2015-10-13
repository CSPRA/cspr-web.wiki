### Description of work flow

After login, the volunteer will be presented "My Assignments" screen where he/she can view the tasks assigned to them. 

**GET /volunteer/myScreeningAssignments**


**Request**

```
http://cspr-web-dev.elasticbeanstalk.com/volunteer/myScreeningAssignments?token=authtoken
```

**Response**

```
{
 "result":[{
            "eventId":1,
            "eventName":"Spot Registration For Throat Cancer",
            "eventType":"register",
         "startingDate":"0000-00-00",
           "endingDate":"0000-00-00",
                 "form":[],
           "cancerType":{
                         "cancerId":1,
                       "cancerName":"Throat Cancer",
                      "description":"Throat cancer refers to cancerous tumors that develop in your throat (pharynx), voice box (larynx) or tonsils."
                        }
            },
          {
            "eventId":4,
          "eventName":"Registration cum Screening camp for Throat Cancer",
          "eventType":"register_screen",
       "startingDate":"2015-12-01",
         "endingDate":"2015-12-10",
               "form":{
                       "formId":1,
                     "formName":"Throat Cancer Detection Form",
              "formDescription":"This form contains ragarding diagnosis of Throat Cancer"
                     },
         "cancerType":{
                  "cancerId":1,
                "cancerName":"Throat Cancer",
               "description":"Throat cancer refers to cancerous tumors that develop in your throat (pharynx), voice box (larynx) or tonsils."
                     }
                }
]}
```