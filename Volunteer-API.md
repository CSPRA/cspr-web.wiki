### Description of work flow

After login, the volunteer will be presented "My Assignments" screen where he/she can view the tasks assigned to them. In order to populate this view, the app should make the following call. By comparing stating and ending date of events, the assignments can be categorized as "Present Events", "Past Events" and "Future Events" with present events being on the top.
The events can of following three types: 
* register : In this case, the volunteer should store only basic information of a patient. No screening is to be performed. Hence in volunteer app, when the volunteer taps on an event of type "register", he/she should not see any option regarding screening. Detailed flow is explained in the next section.
* screen : In this case, the patient is already registered. The volunteer will be assigned some patients to be screened by the admin. Hence on tapping on an event type "screen", the volunteer will be presented a list of patients whose personal information are already presented.

* register_screen: In this case, the volunteer has to perform both registration and screening.

### My Assignments
**GET /volunteer/myScreeningAssignments**


**Request**

```
http://cspr-web-dev.elasticbeanstalk.com/volunteer/myScreeningAssignments?token=authtoken
```

**Response**

```
{
 "results":[{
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

### Event

#### Type : "register"

1. On tapping on event of type "register", the volunteer will be presented with a screen which lists the number of patients registered by volunteer. Let us call this "PatientList ViewController". When there are no registration, the screen will show "No registration done today.". There should be a button called "Register". 
2. Tapping the button, a view/viewcontroller will be presented where the volunteer will enter the patient information. In the end, the information will be stored locally on tapping "Save". Now one entry will be created in "PatientList ViewController".
3. Each cell have an indicator to show whether this entry is synced with the server or not. "Sync" button will be shown when the record is only in device, not on server. On tapping "Sync", the following API call will be made to save the record on the server and "Sync" button will be changed to "Delete". On tapping "Delete", the record will be deleted from local server. 
**POST /registerPatient**
```
http://cspr-web-dev.elasticbeanstalk.com/volunteer/registerPatient?token=token

```
**Request**

```
{
    "eventId" : 1,
    "registeredBy":2,
    "name" : "Patient 1",
    "dob" : "1985-10-01",
    "gender":"male",
    "maritalStatus":"married",
    "address":"Lorem ipsum",
    "homePhoneNumber":12334335,
    "mobileNumber":12345678,
    "email" : "abc@gmail.com",
    "annualIncome" : 300000,
    "occupation":"bussiness",
    "education":"Secondary School",
    "religion" :"Hindu",
    "aliveChildrenCount":0,
    "deceasedChildrenCount":0,
    "voterId":"1234A59",
    "adharId":"12343545"
}
homePhoneNumber,email,voterId,adharId are optional.

```

**Response**

```
{
  "name":"Patient 1",
  "dob":"1985-10-01",
  "gender":"male",
  "maritalStatus":"married",
  "address":"Lorem ipsum",
  "homePhoneNumber":12334335, 
  "mobileNumber":12345678,
  "email":"abc@gmail.com",
  "annualIncome":300000,
  "occupation":"bussiness",
  "education":"Secondary School",
  "religion":"Hindu",
  "aliveChildrenCount":0,
  "deceasedChildrenCount":0,
  "voterId":"1234A59",
  "adharId":"12343545",
  "updated_at":"2015-10-13 12:19:11",
  "created_at":"2015-10-13 12:19:11",
  "id":1
}
```

#### Type : "screen"

In this case, the patients would be registered already. The admin will schedule the screening of those patients and assign the volunteers to start screening. Here is the flow of action:

1. On tapping on event of type "screen", the volunteer will be presented with a screen called "PatientList ViewController". Two API calls will be made, one to fetch the assigned patients and another to fetch questions. Each record of patient will contain "screeningId" which will be used to save data to server. Then the viewcontroller will be populated by the list of patients. Now each cell will indicate whether the screening is complete or not. 

2. On tapping the patient cell, the volunteer will be provided with a tabbar Controller with 3 tabs, Personal Info, Diagnosis Info and Diagnosis Photo.


**GET /volunteer/patients/{eventId}**

**Request**
```
http://cspr-web-dev.elasticbeanstalk.com/volunteer/patients/2?token=token
```
**Response**
```
{
   "results":[
    {
      "screeningId":1,
      "patient":{
           "id":1,
           "name":"Patient 1",
           "dob":"1985-10-01",
           "gender":"male",
           "maritalStatus":"married",
           "email":"abc@gmail.com",
           "annualIncome":300000,
           "occupation":"bussiness",
           "education":"Secondary School",
           "religion":"Hindu",
           "aliveChildrenCount":0,
           "deceasedChildrenCount":0,
           "voterId":"1234A59",
           "adharId":"12343545"
         }
      }
    ]
}
```

**GET queries/{formId}**

***Request***
```
http://cspr-web-dev.elasticbeanstalk.com/queries/1?token=token
```

***Response***
```
Check [this](https://github.com/CSPRA/cspr-web/issues/1) for format of response
```


**POST /diagnosisResponses**

**Request**

```
http://cspr-web-dev.elasticbeanstalk.com/diagnosisResponses?token="token"
```
```
{   "patientId":1,
    "eventId":2,
    "responses":[
    {
        "queryId"  : 19,  
        "boolAnswer":false
    },
    {
        "queryId"  : 20,  
        "boolAnswer":true
    },
    {
        "queryId":18,
        "optionAnswer":{
            "groupId":3,
            "answers":[6,7,8]
        }
    },
    {
        "queryId":1,
        "optionAnswer":{
            "groupId":1,
            "answers":[1]
        }
    }

    ]
}
```
**Response**
```
{"result":{"screeningId":4}}
```

** POST /diagnosisImage/{screeningId}

**Request**
```
http://cspr-web-dev.elasticbeanstalk.com/diagnosisImage/1?token="token"
```
**Response**
```
{result:success}
```
#### Type : "register_screen"

In this case, the volunteer has to do both registration and screening. 
1. On tapping on event of type "register_screen", the volunteer will be presented with a screen called "PatientList ViewController". One API call will be made to fetch questions. There will be a button to indicate start screening.

2. Then the volunteer will be provided with controllers with Personal Info, Diagnosis Info and Diagnosis Photo.

The flow of saving diagnosis information is same as the "screen" type.
1. First the personal details of the patient is stored using the API
**http://cspr-web-dev.elasticbeanstalk.com/patient?token=token**

2. This will return a patientId. This id will be used while storing diagnosis information through the API
**http://cspr-web-dev.elasticbeanstalk.com/diagnosisResponses?token="token"**

3. Finally ScreeningId returned is used to store image using the API 
**http://cspr-web-dev.elasticbeanstalk.com/diagnosisImage/{screeningId}?token="token"**