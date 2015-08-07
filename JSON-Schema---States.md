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
	},
	states: {
		FirstName: {
			isMandatory: true,
			isHidden: false,
			idDisabled: false
		},
		LastName: {
			isMandatory: true,
			isHidden: false,
			idDisabled: false

		}
	}

}


```