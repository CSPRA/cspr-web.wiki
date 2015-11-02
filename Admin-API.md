### Endpoints for admin functions

1. [Fetch Statistics](#fetch-statistics)
2. [Approve Volunteers](#approve-volunteers) 
3. [Approve Doctors](#approve-doctors)
4. [Create Cancer Type](#create-cancer-type)
5. [Create Form](#create-form)
6. [Add Queries to Form](#add-queries-to-form)
7. [Fetch Queries](#fetch-queries)
8. [Create Event](#create-event)
9. [Fetch Events](#fetch-events)
10. [Fetch Event](#fetch-event)
11. [Assign Doctor](#assign-doctor)
12. [Assign Volunteer](#assign-volunteer)
13. [Give Rating](#give-rating)

#### Fetch Statistics

**GET /statistics?token=token**

**Response**

```
{
  "result":{
     "registrations":5,
     "screenings":3,
     "events":4
     }
}
```

#### Approve Volunteers

**POST /approveVolunteer/{volunteerId}token=token**

**Response**

```
{
  "result" : "success"
}
```

#### Approve Doctors

**POST /approveDoctor/{doctorId}token=token**

**Response**

```
{
  "result" : "success"
}

```

#### Create Cancer Type

**POST /cancerType?token=token**

**Request**

```
{
"name":"Mouth",
"Description":"lorem ipsum"
}
```

**Response**

```
{
 "cancerTypes":{
    "id":5,
    "name":"Mouth",
    "Description":"lorem ipsum"
   }
}

```
#### Fetch Cancer Type

**GET /cancerTypes?token=token**

**Request**

```
No parameter
```

**Response**

```
{
 "cancerTypes":[{
    "id":5,
    "name":"Mouth",
    "Description":"lorem ipsum"
   },
   {
    "id":6,
    "name":"Skin",
    "Description":"lorem ipsum"
   }]
}
```
#### Create Form

**POST /createDetectionForm?token=token**

**Request**

```
{
    "name":"Mouth Cancer Detection Form",
    "description" :"This form contains questions related to mouth cancer detection",
    "cancerId" : 2
}
```
```
***Response**
{
    "result": {
          "id":10,
          "name":"Mouth Cancer Detection Form",
          "description":"This form contains questions related to mouth cancer detection",
          "cancerId": 2,
          "createdBy":1,
          "created_at":2015-10-30 12:09:28,
          "updated_at":2015-10-30 12:09:28
        }
}
```
#### Add Queries to Form

**POST /addQuery/{formId}?token=token**

**Request**

```
{
   "sectionId" : 2,
   "questionId" : 3,
   "questionType : "single choice",
   "optionGroup" : 3,
   "order" : 4,
   "units" : null,
   "parentQueryId" : 1,
}
```

**Response**

```
{
   "id" : 4,
   "sectionId" : 2,
   "questionId" : 3,
   "questionType : "single choice",
   "optionGroup" : 3,
   "order" : 4,
   "units" : null,
   "parentQueryId" : 1,
}

questionType can take one of these values('text', 'number','boolean','single choice','multiple choice')

```

#### Fetch Queries

**GET /queries/{formId}?token=token**

**Request**

```
No parameter

```

**Response**

```
{
 sections : [
   {
    "sectionId":1,
    "sectionName":"Lifestyle Habits",
    "questions":{
      "queryId":1,
      "questionId":1,
      "title":"Do you smoke?",
      "type":"single choice",
      "order":1,
      "units":null,
      "options":[],
     "questions":[]
     }
   }];
}
```

#### Create Events

**POST /events?token=token**

**Request**

```
{
  "name" : "Throat Cancer Registration cum Screening Camp",
  "cancerId": 2,
  "startDate":2015-10-30,
  "endDate":2015-12-30,
  "eventType":"register_screen",
  "formId" : 2
}

eventType can take one of the following values('register','screen','register_screen').
For 'register' type event formId is nil. FormId refers to the form(a set of questions) to be used while screening the patients. For 'register' type event, we just need the personal information. Hence formId is nil.

```

#### Fetch Events

**GET /events?token=token**

**Request**

```
{
 "cancerType":2
}
```

**Resonse**

```
{
"cancerTypes":[
   {
     "id":1,
     "name":"Throat Cancer",
     "description":"Throat cancer refers to cancerous tumors that develop in your throat (pharynx), voice box (larynx) or tonsils.",
     "created_at":"2015-10-30 12:10:19",
     "updated_at":"2015-10-30 12:10:19"
    },
    {
      "id":2,
      "name":"Skin Cancer",
      "description":"Skin Cancer is a type of disease where malignant cancer cells are to be found in the outer layer of skin of a person.",
      "created_at":"2015-10-30 12:10:19",
      "updated_at":"2015-10-30 12:10:19"
    }]
}
```

### Fetch Event

**GET /event?{eventId}?token=token**

**Resonse**

```
{
 "result":
   {
     "id":1,
     "name":"Throat Cancer",
     "description":"Throat cancer refers to cancerous tumors that develop in your throat (pharynx), voice box (larynx) or tonsils.",
     "created_at":"2015-10-30 12:10:19",
     "updated_at":"2015-10-30 12:10:19"
    }
}
```

#### Assign Doctor

**POST /appointment?token=token

**Request**

```
{
  "doctorId" : 1,
  "screeningId": 10
}

```

**Response**

```
 {
  "result":
   {
     "doctorId":4,
     "screeningId":2,
     "requestedBy":2,
     "status":"pending",
     "updated_at":"2015-11-02 09:59:33",
     "created_at":"2015-11-02 09:59:33",
     "id":8
   }
}
```

#### Assign Volunteer

**POST /assignment/{eventId}?token=token**

**Request**

```
{
 "volunteerId":6,
 "startDate":"2015-11-15",
 "endDate":"2015-12-15"
}
```

**Response**

```
{
 "result":  
  {
   "id":5,
   "eventId":2,
   "volunteerId":6,
   "startingDate":"2015-11-15",
   "endingDate":"2015-12-15",
   "created_at":"2015-11-02 10:48:17",
   "updated_at":"2015-11-02 10:48:17" 
 }
}
```
#### Fetch volunteers for events

**GET /assignments/{eventId}?token=token**

**Response**

```
{
 "result":[
   {
    "id":2,
    "startingDate":"2015-11-15",
    "endingDate":"2015-12-15",
    "volunteer":{
       "id":2,
       "name":"volunteer1",
       "email":"volunteer1@gmail.com"
     }
   },
   {
     "id":6,
     "startingDate":"2015-11-15",
     "endingDate":"2015-12-15",
     "volunteer":{
        "id":6,
        "name":"volunteer2",
        "email":"volunteer2@gmail.com"
      }
   }
]}
```
#### Give Rating

**POST /rating?token="token"**

Rating should be from 1 to 5

**Request**

```
{
 "userId":3,
 "ratingValue":3.5
}
```

**Response**

```
{
 "result":
  {
    "rating":4 
  }
}
```

#### Custom Questionnaires

The following APIs help to create custom questionnaires depending upon the type of cancers. 

* Entities Involved: Section, Question, Option Group, Options, Response, Option Response.

A questionnaire consists of a number of questions which are grouped under relevant sections. Each question can be one of the following type : text answer, numerical answer, boolean type, option type (single correct choice/ multiple correct choice).


