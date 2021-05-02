## Business Information Model
Schema for Querying Business (reflects business of User stored in JWT Token)
```
query {
    business {
        id
        name
        phoneNumber
        email
        address
        availabilityList {
            dayOfWeek
            startTime
            endTime
        }
    }
}
```
Mutation for creating both Owner (admin) and Business
```
mutation {
    createOwnerAndBusiness(
        owner: {
            user: {
                firstName: "first name",
                lastName: "last name",
                password: "password",
                email: "email",
            },
            address: "address",
            city: "city",
            phoneNumber: "phone number",
            state: "state",
            zipcode: "zip code"
        },
        business: {
            name: "name",
            phoneNumber: "phone number",
            email: "email",
            address: "address",
            availabilities: [
                {
                    dayOfWeek: MONDAY,
                    startTime: "9:00",
                    endTime: "12:00"
                },
                {
                    dayOfWeek: MONDAY,
                    startTime: "1:00",
                    endTime: "7:00"
                }
            ]
        }
    ) {
        owner {
            user {
                id
                email
            }
            birthDate
            address
            city
            phoneNumber
            state
            zipcode
        }
        business {
            id
            name
            phoneNumber
            email
            address
            availabilityList {
                dayOfWeek
                startTime
                endTime
            }
        }
        created
    }
}
```

Mutation for updating Business (Owner only)
- exception thrown if new name is the same as another business' name.
- all old availabilities removed if new ones specified
```
mutation {
    updateBusiness(
        name: "New Business Name",
        availabilities: [
            {
                dayOfWeek: MONDAY,
                startTime: "9:00",
                endTime: "12:00"
            },
            {
                dayOfWeek: MONDAY,
                startTime: "1:00",
                endTime: "7:00"
            }
        ]
    ) {
        business {
            id
            name
            phoneNumber
            email
            address
            availabilityList {
                dayOfWeek
                startTime
                endTime
            }
        }
        updated
    }
```