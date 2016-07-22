#Currently Implemented Server Routes#

### /activities #
  * GET - not sure what it is supposed to do?

### /classes/{actual_class_id}
  * GET - retrieves the actual class instance for a given actual_class_id
  * PUT - Adds the reflection to an actual class instance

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

### /knowledgearea #
  * GET - retrieves all the knowledge area objects from the database
  * POST - creates a new knowledge area

### /knowledgearea/:id #
  * GET - retrieves a single knowledge area's information from the database
  * PUT - updates the given knowledge area's id with the new information provided

### /hello #
  * GET - default NES route that has auth enabled

### /login #
  * GET - returns the currently logged in user object w/o the password
  * POST - allows a user to login with valid credentials when given an email + password

### /logout #
  * POST - removes the session token from the server's cache and the cookie from the browser's cache

### /nes/auth #
  * GET - Authenticates NES by creating a cookie for the socket when a valid, logged-in user hits this endpoint

### /offering/:id/outcomes #
  * GET - retrieves a list of learning outcomes for a given offering_id includes the offering object and knowledge_areas nested
  * POST - creates a new learning outcome and associates it to the given offering_id

### /offering/:id/outcomes/:id #
  * GET - retrieves the specific learning outcome object for the given learning_outcome_id
  * PUT - updates the associated learning outcome object for the given learning_outcome_id with the new payload params

### /ping #
  * GET - replies pong to test server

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
  * GET - retrieves all the section objects from the database (includes: users, relationship_ids, sectionSchedule, sequence.offering.course.[prefix, department])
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
  * GET - retrieves a list of users from the database for a given section_id where the relationship_type_id is specified
  * POST - associates the current user to a given section based on the relationship_type_id given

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

### /user/:id/sections #
  * GET - gets the sections that a given user_id has a relationship to