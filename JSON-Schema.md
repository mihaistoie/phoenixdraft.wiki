![](https://raw.github.com/mihaistoie/phoenixdraft/master/images/address.png)


### Json schema for User

```
{
	type: "object",
        lookups: {
                                 Country: {
					type: "object",
					properties: {
						Code: { type: "string" },
						Title: { type: "string" }
					},
					$reference: {
						entity: "Country",
						mapping: {
							"countryCode": "Code",
                                                        "countryTitle": "Title",
							"codePostal": ""
						}
					}
				},
        },
	properties: {
		FirstName: {
                        title:"Prenom",
			type: "string"
		},
		LastName: {
			type: "string"
		},
		Gender: {
			type: "string",
			enum: ['M', 'F'],
			$enumNames: ['Male', 'Female'] //extention
		},
		Address: {
			//composition
			type: "object",
			properties: {
				City: {
					type: "object",
					properties: {
						Code: { type: "string" },
						PostalCode: { type: "string" }
					},
					$reference: {
						entity: "City",
						mapping: {
							"cityCode": "Code",
                                                           
							"postalCode": "PostalCode"
						},
						filter: {
							op: "=",
							left: "countryCode",
							right: "{{countryCode}}"
						}
					}
				},

				countryCode: {
				     type: "string",
                                     
        			},
				countryTitle: {
				     type: "string"
                                       
				},
				cityCode: {
					type: "string"
				},
				postalCode: {
					type: "string"
				}
			}

		}
	}
}
```

### Json schema for Country

```
{
	type: "object",
	properties: {
		Code: {
			type: "string"
		},
		Title: {
			type: "string"
		}
	}
}


```

### Json schema for City

```
{
	type: "object",
	properties: {
		Country: {
			type: "object",
			properties: {
				Code: { type: "string" },
				Title: { type: "string" }
			},
			$reference: {
				entity: "Country",
				mapping: {
					"countryCode": "Code"
				}
			}
		},
		Code: {
			type: "string"
		},
		PostalCode: {
			type: "string"
		},
        countryCode: {
			type: "string"
		}
	}
}

```