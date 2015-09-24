![](https://raw.github.com/mihaistoie/phoenixdraft/master/images/address.png)


### Json schema for User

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
			enumNames: ['Male', 'Female'] //extention
		},
		Address: {
			//composition
			type: "object",
			lookups: {
				Country: {
					data: {
						$type: "odata",
						$pagination: true,
						$cache: false, /* Can be true only if pargination = false */
						$params: {
							$entity: "Country",	
						}
					},
					primaryKey: "Code", // comma separated
					mapping: {
						"countryCode": "Code",
						"countryTitle": "Title",
						"codePostal": "",
						"codeCountry": ""
					}
				},
				City: {
					entity: "City",
					primaryKey: "countryCode,Code,PostalCode",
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
			properties: {
				countryCode: { type: "string", },
				countryTitle: { type: "string" },
				cityCode: { type: "string" },
				postalCode: { type: "string" }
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
	lookups: {
		Country: {
			data: {
				$params: {
					$url: "/api/rest/codif",
					$query: {
						table: "Products"
					}
				},
				$output: { documents: "$data.value" }
			},
			primaryKey: "Code",
			mapping: {
				"countryCode": "Code"
			}
		}
	},
	properties: {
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

### Pagination
### Cache


