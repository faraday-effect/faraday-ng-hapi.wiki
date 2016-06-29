#Currently Implemented Server Routes#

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

### /hello #
  * GET - default NES route that has auth enabled

### /login #
  * GET - returns the currently logged in user object w/o the password
  * POST - allows a user to login with valid credentials when given an email + password

### /logout #
  * POST - removes the session token from the server's cache and the cookie from the browser's cache

### /nes/auth #
  * GET - Authenticates NES by creating a cookie for the socket when a valid, logged-in user hits this endpoint

### /offering/:id/relationships/{relationships_type_id} #
  *GET - retrieves a list of users from the database for a given offering_id where the relationship_type_id is specified

### /prefixes #
  * GET - retrieves all the prefix objects from the database
  * POST - creates a new prefix object

### /prefixes/:id #
  * GET - retrieves a prefix object based on the prefix_id given
  * PUT - updates the given prefix_id with the new given information

### /relationships #
  * GET - retrieves all the relationship_types for sections/offerings

### /relationships/:id #
  * GET - retrieves a specific relationship_type object for a sections/offerings

### /sections #
  * GET - retrieves all the section objects (includes: userRelationship.relationshipType, sectionSchedule, sequence.offering.course.[prefix, department])
  * POST - Creates a new section object from the given information

### /sections/:id #
  * GET - retrieves a section object (includes: userRelationship.relationshipType, sectionSchedule, sequence.offering.course.[prefix, department])
  * PUT - updates a section object with the new given information

### /sections/:id/attendance
  * GET - Responds with an attending:bool value of whether or not the current user is attending a given section of a class
  * POST - Marks the student as present once the class has begun
  * DELETE - Marks the student as signed out if they leave class before the teacher ends class

### /sections/:id/classes #
  * GET - retrieves the actual class instances for a given section_id
  * POST - creates an actual class instance so that a professor has official started class
  * DELETE - Puts an end_time on the null end_time actual class instance and officially ends class

### /sections/:id/enroll #
  * POST - Allows a student to self-enroll into a given section_id, prevents against double enrolling in the same section

### /sections/:id/relationships/{relationships_type_id} #
  *GET - retrieves a list of users from the database for a given section_id where the relationship_type_id is specified

### /sections/:id/users/:id/attendance #
  * POST - allows a user to be marked as being present to a given section
  * DELETE - allows a user's attendance record to have them marked as being signed out

### /sections/:id/users/:id/enroll #
  * POST - Allows a user to enroll a user_id in a section_id, prevents against double enrolling in the same section

### /terms #
  * GET - retrieves all the terms from the database
  * POST - creates a new term with the given information

### /terms/:id #
  * GET - retrieves the information for a given term from the database
  * PUT - updates the information for a given term_id with the new information passed in

### /users #
  * GET - retrieves all the users from the database
  * POST - creates a new user with the given information

### /user/:id #
  * GET - retrieves information about the current user from the database

#Deprecated Routes/Information#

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
* **/sections/:id/enroll**
  * associates a user to a section of a course 
  * POST
* /sections/:id/users
  * GET
    * `[{id, first_name, last_name, relationship_to_section}]`
    * List of users for section with relationship
* **/sections/:id/users/:id/attendance**
  * POST, DELETE -- mark attendance for specified user in section (no `code` required)
* **/sections/:id/users/:id/enroll**
  * enrolls a user to a section
  * POST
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