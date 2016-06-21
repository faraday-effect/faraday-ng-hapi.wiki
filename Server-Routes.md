**bold indicates completed & pushed routes**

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