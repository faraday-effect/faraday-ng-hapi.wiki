### /courses #
  * GET - retrieve all the courses from the db (includes: prefix, department, sections.sectionSchedule)
  * POST - create a new course with the provided information

### /courses/:id #
  * GET - retrieve the course object associate with :id (includes: prefix, department, sections.sectionSchedule)
  * PUT - updates the given course_id with new information provided

### /courses/:id/sections #
  * GET - retrieves all the sections for a given course_id (includes: sectionSchedule)

### /departments #
  * GET - retrieves all the departments from the database
  * POST - creates a new department

### /departments/:id #
  * GET - retrieves the department object associated with :id
  * PUT - updates the given department_id with the new information provided

### /departments/:id/prefixes #
  * GET - retrieves all the department objects from the database with their nested prefixes

### /departments/:id/prefixes/:id #
  * POST - Associates a prefix to a department
### /login #
  * GET - returns the currently logged in user object w/o the password
  * POST - allows a user to login with valid credentials when given an email + password
* **/sections**
  * GET
    * `[{id, prefix, number, title, teacher, start_time, stop_time, days, role}]`
    * List of sections for the currently logged in user
    * `title` is course title
    * `role` is the users relationship with the section
* **/sections/:id**
  * GET
    * `[{id, prefix, number, title, teacher, start_time, stop_time, days, role}]`
    * `title` is course title
    * `role` is the users relationship with the section
* **/sections/:id/attendance**
  * GET -- indicates if the user is currently attending
  * POST
    * `{code: string}`
    * Attend the section if possible
  * DELETE -- leave the class if attending
* /sections/:id/enroll
  * associates a user to a section of a course 
  * POST
* /sections/:id/users
  * GET
    * `[{id, first_name, last_name, relationship_to_section}]`
    * List of users for section with relationship
* /sections/:id/users/:id/attendance
  * POST, DELETE -- mark attendance for specified user in section (no `code` required)
* /sections/:id/users/:id/enroll
  * enrolls a user to a section
  * POST, DELETE
* **/sections/:id/classes**
  * POST, DELETE — start and stop a class for the section
* **/section/:id/classes**
  * GET - get's the actual classes for a course
* **/classes/:id**
  * POST - updates the reflection for the actual class
* **/courses**
  * GET
    * `[{prefix, number, title, sections: [{start, stop, days, credits, teacher}]}]`
    * List of courses with sections for each course
* **/courses/:id**
  * GET - `[{prefix, number, title, sections: [{start, stop, days, credits, teacher}]}]`