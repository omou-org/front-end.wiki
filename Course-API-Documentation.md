# Course API
The course api contains both courses and enrollments. 

## Updating All Sessions
To update all sessions, we need to make a PATCH request to "/course/catalog/{id}" and update the associated field. 
Example: To edit all session start times, we will make a PATCH request to "/course/catalog/{id}" to update the start time.

For this to work, all PATCH requests **must include** "start_time" and "end_time" even if these fields are not changed.

NOTE: end date can be changed. If it's changed then the course will extend until that date. 

Example Create Mutation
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
        }
    }
```