## Business Information Model
Schema for Querying Business (query using either name or id)
```
query {
    business(name: "name", id: id) {
        id
        name
        phone
        email
        address
    }
}
```

Mutation for Creating Business and Updating (specify id filter as well)
```
mutation {
    createBusiness(name: "name", phone: "phone", email: "email", address: "address") {
        business {
            id
            name
            phone
            email
            address
        }
    }
}
```