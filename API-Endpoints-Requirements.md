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
GET: `account/note/?user_id=2` 
### Request Body 
none
### Response Body: 
``` 
[
    {
        "id": 1,
        "user": 2,
        "timestamp": "2019-10-21T04:41:37.400653Z",
        "title": "Note Title",
        "body": "This is my note body. Yolo.",
        "important": false,
        "complete": false
    },
    {
        "id": 2,
        "user": 2,
        "timestamp": "2019-10-21T19:15:57.116555Z",
        "title": "Note 2 Title",
        "body": "This is my second note.",
        "important": true,
        "complete": false
    },
    ...
]
```   
## Create new Note
### Description
Request to create new note for specific user
### Sample call
POST: `account/note/` 
### Request Body 
``` 
{
    "user": 1,
    "title": "Daniel's New Note",
    "body": "This is the body.",
    "important": true,
    "complete": true
}
``` 
### Response Body: 
``` 
{
    "id": 3,
    "user": 1,
    "timestamp": "2019-10-22T20:08:58.809121Z",
    "title": "Daniel's New Note",
    "body": "This is the body.",
    "important": true,
    "complete": true
}
```   
## Update specific Note
### Description
Request to update a specific note with note id
<br/>
Sample: Updates note (id=1) with new title (first note in example above)
### Sample call
PATCH: `account/note/1` 
### Request Body 
```
{
    title: "reminder for daniel to do things"
}
```
### Response Body 
The updated note.
``` 
{
    "id": 1,
    "user": 2,
    "timestamp": "2019-10-21T04:41:37.400653Z",
    "title": "reminder for daniel to do things",
    "body": "This is my note body. Yolo.",
    "important": false,
    "complete": false
}
```   

## Delete specific Note
### Description
Request to delete a specific note with note id
<br/>
Sample: Deletes note with id=1. If note with id=1 does not exist, 404 error is thrown.
### Sample call
DELETE: `account/note/1/` 
### Request Body 
``` 
none
``` 
### Response Body 
The updated note.
```
none
```
or
```
{"detail":"Not found."}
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

# Payments

## Get Payment History (general)

### Description
Gets the entire payment history for all students

### Request format
GET: `/payments/` 

### Response format 

```
{
    studentID1: {
        courseID1: {
            paymentID1: {
                method: "Credit Card" / "Cash" / "Check", // payment method
                sessions: integer, // number of sessions paid for
                date: date string, // date of payment
                discount: array of strings, // discount for the payment (pulled from the general payment involving this specific payment - see post request)
                fee: integer // any extra fees paid for the course (such as material fees)
            },
            // all payments for the course
            paymentID2, paymentID3, paymentID4, ...
        },
        // all courses paid for the student
        courseID2, courseID3, courseID4, ...
    },
    // all students
    studentID2, studentID3, studentID4, ...
}
```

## Get Payment History (specific)

Lower priority than the general `GET`

### Description
Gets the entire payment history for the given student 

### Request format
GET: `/payments/{student_id}` 

### Response format 

```
{
    courseID1: {
        paymentID1: {
            method: "Credit Card" / "Cash" / "Check", // payment method
            sessions: integer, // number of sessions paid for
            date: date string, // date of payment
            discount: array of strings // discount codes for the payment
            fee: integer // any extra fees paid for the course (such as material fees)
        },
        // all payments for the course
        paymentID2, paymentID3, paymentID4, ...
    },
    // all courses paid for the student
    courseID2, courseID3, courseID4, ...
}
```

## Post Payment History

### Description
Post a payment for the given student 

### Request format
POST: `/payments/{student_id}` 

### Request Body 
```
{
    method: "Credit Card" / "Cash" / "Check", // payment method
    payments: [
        {
            course_id: integer, // course paid for
            sessions: integer, // number of sessions paid for
            fee: integer // any extra fees paid for the course (such as material fees)
        },
        // as many paid for courses as necessary
        {}, {}, {}, ...
    ],
    discount: array of strings // discount codes for the specific course paid
}
```

### Response format 

```
Should post a payment to the student's history.
Also add the current date to the posted payment.
This payment should be broken up into its individual courses when the `get` request is called - apply discount, date, method to each course payment.
```

## GET Account Search Query

### Description
Given a search query, look for its match in account models.

### Request format
GET: `/search/account/?query=query` 

### Request Body 
N/A

### Response format 

```
{
    first_name: string, 
    last_name: string, 
    role: string,
    id: integer, 
    email: string, 
}
```

## GET Session Search Query

### Description
Given a search query, look for its match in session models.

### Request format
GET: `/search/session/?query=query` 

### Request Body 
N/A

### Response format 

```
{
    "count" : int
    "page" : string
    "results" : [
        {
            date: string, 
            time: string, 
            course: {
               title: string, 
               course_id: string, 
               subject: string,
               instructor: string, 
            },
        }
        ...
    ]
}

```

## GET Course Search Query

### Description
Given a search query, look for its match in course models.

### Request format
GET: `/search/course/?query=query` 

### Request Body 
N/A

### Response format 

```
{
    "count" : int
    "page" : string
    "results" : [
    {
            date_start: string,
            date_end: string, 
            course: {
               title: string, 
               course_id: string, 
               subject: string,
               instructor: string, 
            },
        },
        ...
    ]
}
```