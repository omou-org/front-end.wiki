# Course API
### This API touches Course, CourseAvailability, and Session models.
**Course model** contains information pertinent to each course (tutoring/small group/class). The only scheduling info it stores is start_date and end_date.

**CourseAvailability model** contains scheduling information regarding to weekly course sessions such as day of week, start/end time, and the number of sessions that belong to this availability. It has a relationship to Course.

**Session models** contains more specific info regarding scheduling and logistics such as start_datetime and end_datetime. It has a relationship to CourseAvailability.

### Relationships:
![](https://i.paste.pics/AQQQ1.png)

<details>
<summary>How do I create/edit a course?</summary>

### Example create course mutation below (to edit a course just add "id: __id__")

If a course availability is edited midway through, the old sessions and availabilities before the current date will be saved and can be accessed through sessions. The old availabilities will be set to active: false.

To keep using an old availability when removing another availability or adding a new availability, simply specify it in the availabilities parameter again. It will stay active: true.

activeAvailabilityList keeps track of all active availabities

availabilityList keeps track of all availabilities. 
       
```
    createCourse(
        courseLink: "myzoomcall.com",
        courseLinkDescription: "This is the class link",

        title: "C++",
        description: "Course teaches C++",
        courseType: CLASS,
        academicLevel: ELEMENTARY_LVL,
        instructor: 6,

        room: "Stanford Room",
        maxCapacity: 8,
        courseCategory: 1,
        totalTuition: "1000.00",
        
        startDate: "2020-11-12T13:34:00.000",
        endDate: "2021-01-20T13:34:00.000",
        isConfirmed: true,

        availabilities: [
            {
                dayOfWeek: TUESDAY,
                startTime: "10:00",
                endTime: "11:00"
            },
            {
                dayOfWeek: THURSDAY,
                startTime: "10:00",
                endTime: "11:00"
            }
        ]
    ) {
        course {
            academicLevelPretty
            id
            title
            description
            courseType
            academicLevel
            instructor {
                user {
                    firstName
                    lastName
                }
            }
            courseLink
            courseLinkDescription
            courseLinkUpdatedAt

            activeAvailabilityList {
                id
                dayOfWeek
                startTime
                endTime
                numSessions
            }
            availabilityList {
                id
                dayOfWeek
                startTime
                endTime
                numSessions
            }
        }
    }
```
</details>

<details>
<summary>How do I query the sessions that belong to a specific availability?</summary>

### You can query courseAvailability for the sessionSet

Fun Fact: If there is a direct mapping relationship like Session -> CourseAvailability then you can use the attribute "model_name + Set" to query all.

Ex) session + Set -> sessionSet

```
query {
    courseAvailability(availabilityId: 36) {
        dayOfWeek
        startTime
        endTime

        sessionSet {
            id
            title
            course {
                id
                title
            }
        }
    }
}
```

</details>