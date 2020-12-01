<details>
<summary>How to create an interest?</summary>

```
mutation {
    createInterest(parent: 2, course: 17) {
        interest {
            id
            parent {
                user {
                    id
                    firstName
                    lastName
                }
            }
            course {
                id
                title
            }
        }
    }
}
```
</details>


<details>
<summary>How to get courses a parent is interested in?</summary>

```
query {
    interests(parentId: 2) {
        id
        parent {
            user {
                id
                firstName
                lastName
            }
        }
        course {
            id
            title
        }
    }
}
```
</details>

<details>
<summary>How to get all parents interested in a course?</summary>

```
query {
    interests(courseId: 2) {
        id
        parent {
            user {
                id
                firstName
                lastName
            }
        }
        course {
            id
            title
        }
    }
}
```
</details>