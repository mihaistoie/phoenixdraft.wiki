```
{
  type: "object",
  properties: {
    FirstName: {
       type: "string"
    },
    LastName: {
       type: "string"
    },
    Gender: {
       type: "string",
       enum: ['M', 'F'],
       enumNames: ['Male', 'Female'],
    },
    Address: {
       //composition
       type: "object"
    },
  }
}
```