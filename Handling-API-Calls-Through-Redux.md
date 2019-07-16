## Initial Redux State Organization
```
{ 
    "Authentication": {}, 
    "SignUpForm":{},
    "RegistratrionForms": { 
        student: {},
        teacher: {},
        course: {},
        tutoring: {},
    },
    "Course": {},
    "Users": {},
}
```

## Types of API Actions
| Action Prefix/Suffix | Purpose                               |
|----------------------|---------------------------------------|
| _SUCCESSFUL          | Successful response from API request  |
| _FAILED              | Failed response from API request      |
| _LOADING             | Response still loading on API request |

## Conventions
### User Data
Anything related to user data (i.e. instructors, students, parents, admin, receptionists, etc.) should be placed in the user model
- `userActions.js` should handle making API requests related to users.
- `userReducer.js` should handle storing the responses into the Users state. 
### Courses Data
Data related to courses (i.e. catalog, roster, categories, etc.) should be stored in the Course model.
- `courseActions.js` should handle making API requests related to courses.
- `courseReducer.js` should handle storing the responses into the Course state. 
### Handling other data 
Please consult and discuss with @dhuangg or @jerrylinew for handling other data.