# Course API
The course api contains both courses and enrollments. 

## Updating All Sessions
To update all sessions, we need to make a PATCH request to "/course/catalog/{id}" and update the associated field. 
Example: To edit all session start times, we will make a PATCH request to "/course/catalog/{id}" to update the start time.

For this to work, all PATCH requests **must include** "start_time" and "end_time" even if these fields are not changed.

NOTE: end date can be changed. If it's changed then the course will extend until that date. 