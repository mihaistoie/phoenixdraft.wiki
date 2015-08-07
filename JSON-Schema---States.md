### ` States`

```
{
    type: "object",
	properties: {
		FirstName: {
			title: "Prenom",
			type: "string"
		},
		LastName: { type: "string" },
		Gender: {
			type: "string",
			enum: ['M', 'F'],
			enumNames: ['Male', 'Female'] 
		}
	}

}

```