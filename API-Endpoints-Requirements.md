This is an overview of all of the endpoints required for the frontend to function. This will cover the following features:
- Dashboard
- Scheduler
- Registration
- Accounts
- Payments
- Admin Actions

The below describes the endpoints by providing a sample request and response. Assume the token field is in all of the requests.

# Dashboard
This is the main view/landing page when a user logs in. The purpose of this page is to empower the user to take actions to help the organization accomplish more. Whether it is reminding users of unpaid courses or keeping an eye out on stray activities, this page helps users get more things done. 

## Get Upcoming Sessions
### Description
Request for all upcoming sessions at the time of request.
### Sample call
GET: `/scheduler/upcoming-sessions` 
### Request Body 
none
### Response Body: 
``` 
{
     upcoming_sessions: {
        1: {
            session_id: 1,
            course_id: 1,
            start: "2020-01-22T16:55",
            instructor_id: 33,
            num_students: 5,
        }, 
        ...
      }
  }
```
## Get Notes by User
### Description
Request for all notes under the logged in user's account.
### Sample call
GET: `/notes/` 
### Request Body 
```
{
    user_id: 4,
}
```
### Response Body: 
``` 
{
     notes: {
        1: {
            note_id: 1,
            title: "",
            timestamp: "2020-01-22T16:55",
            body: "This is a note to remind Daniel to finish this document",
            important: true,
            complete: false,
        }, 
        ...
      }
  }
```   
## Update Notes by User
### Description
Request to update a specific note by a user
### Sample call
PUT: `/notes/` 
### Request Body 
```
{
    note_id: 1,
    title: "reminder for daniel to do things",
}
```
### Response Body 
The updated note.
``` 
{
     note: {
            note_id: 1,
            title: "reminder for daniel to do things",
            timestamp: "2020-01-22T16:55",
            body: "This is a note to remind Daniel to finish this document",
            important: true,
            complete: false,
      }
  }
```   
## Get Accounts last updated
### Description
Request to get a list of 15 accounts that were recently changed by anybody in the organization at the time of the request. This is to give the user quick access to make corrections/check recently updated information. 
### Sample call
GET: `/accounts/recent-update` 
### Request Body 
none
### Response Body 
``` 
{
     updated_accounts: {
        // user_id : { timestamp of last update }
          23: {
             timestamp: "2020-01-22T16:55",
           },
          44: {
             timestamp: "2020-01-22T12:35",
           },
         ...
  }
```  
## Get Student Accounts with outstanding payments by time
### Description
Request to get a list of up to 10 students with outstanding payments. These will be students who are about to com into the tutoring center. Here is the feature mockup for reference.

### Sample call
GET: `/accounts/outstanding-payments` 
### Request Body 
Given a specific time frame - "past hour","this day", "this week" 
```
{
     timeFrame: "past hour",
}
```
### Response Body 
``` 
{
     accounts: [
           {
             user_id: 23,
             paid_sessions_left: -1,
             amount_due: 70,
             course_id: 6, 
           },
         ...
     ]
  }
``` 
# Scheduler
These endpoints are for getting, creating, and updating anything related to schedules (course sessions). For terminology, a "course" is an event with multiple "session" occurrences; a "session" is an occurrence of a course given a specific time/place. 
## Get Sessions By month
### Description
Request to get a list of all the sessions in a given month. 

### Sample call
GET: `/scheduler/sessions` 
### Request Body 
```
{
     month: "september",
}
```
### Response Body 
``` 
{
     sessions: {
   //course_id : sessions
        1: {
           1: {
                    session_id: 1,
                    start: '2020-01-07T10:30',
                    end: '2020-01-07T14:00',
                    course_id: 1,
                    instructor: 3,
                    room_id: 2,
                },
                ... more sessions
          },
          ... more courses
     }
  }
``` 


## Delete Single Session
### Description

Request to delete a single occurrence of a session.

### Sample call
DELETE: `/scheduler/sessions/` 
### Request Body 
```
{
     sessionID: 1,
}
```
### Response Body 
```
Should delete a single session
```

## Delete All Sessions
### Description
Request to Delete all sessions in course

### Sample call
DELETE: `/scheduler/sessions/delete-all` 
### Request Body 
```
{
     CourseSessions: 1,
}
```
### Response Body 
``` 
Should delete all sessions per the courseID
``` 


## Post Single Course 
### Description
Request to add a course

### Sample call
POST: `/scheduler/sessions/` 
### Request Body 
``` 
1: {
                course_id: 1,
                title: "6th Grade Math Placement Test Prep",
                schedule: {
                    start_date: "2020-01-07",
                    end_date: "2020-04-02",
                    start_time: "T10:30",
                    end_time: "T14:00",
                    days: [2],
                },
                instructor_id: 10,
                tuition: 450,
                capacity: 20,
                grade: 6,
                description: "This course is to prepare 5th grade students to pass 
                              the 6th grade math placement test. "
                room_id: 2,
                type: "C",
                subject: "Math",
                tags: ["Test Prep", "Common Core", "All School Districts"],
                roster: [],
    }

``` 

### Response Body 


```
Should upload a single event to courses
```


