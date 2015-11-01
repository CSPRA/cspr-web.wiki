### Description Admin Functions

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