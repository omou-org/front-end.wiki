### How to reset a user's password?

resetPassword mutation:
* Specify a user using either userId or userName or both.
* status: 'failure' or 'success'

```
mutation {
    resetPassword(userId: 2, username: "homer@gmail.com", newPassword: "yolo") {
        status
    }
}
```