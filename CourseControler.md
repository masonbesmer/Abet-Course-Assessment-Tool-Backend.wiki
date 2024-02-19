# CourseControler

[Home](https://github.com/masonbesmer/Abet-Course-Assessment-Tool-Backend/wiki)

## Functionality
Course Controller is a class that interacts with the database to handle courses.

AddCourse: Adds a new course for a specified term and year. Requires coordinator role for authorization.

GetCourse: Retrieves information about a specific course for a given term, year, department, and course number. Requires coordinator role for authorization.

EditCourse: Edits an existing course with new values. Requires coordinator role for authorization.

DeleteCourse: Deletes a course for a specified term, year, department, and course number. Requires coordinator role for authorization.

GetSectionsByCourse: Retrieves sections related to a specific course for a given term, year, department, and course number. Requires coordinator role for authorization.

GetMajorsThatRequireCourse: Retrieves majors that require a specific course for a given term, year, department, and course number. Requires coordinator role for authorization.

GetCoursesByDepartment: Retrieves courses offered by a specific department for a given term and year. Requires coordinator role for authorization.

GetCourseNamesByDepartment: Retrieves course names offered by a specific department for a given term and year. Requires coordinator role for authorization.

GetDepartments: Retrieves departments for a given term and year. Requires coordinator role for authorization.

GetMajorOutcomesSatisfied: Retrieves major outcomes satisfied by a specific course for a given term, year, department, and course number. Requires coordinator role for authorization.

GetCoursesByCoordinator: Retrieves courses managed by a specific coordinator for a given term, year, and coordinator EUID. Requires coordinator role for authorization.

## Variables & Functions
### Variables
    [Authorize(Roles = RoleTypes.Coordinator)] - Used for role-based authorization.
    term - Represents the term for which the operation is performed.
    year - Represents the year for which the operation is performed.
    department - Represents the department for which the operation is performed.
    courseNumber - Represents the course number for which the operation is performed.
    NewValue - Represents the new value for editing a course.
    coordinatorEUID - Represents the coordinator's EUID for getting courses by coordinator.
### Functions
    AddCourse(string term, int year, Course course)
    GetCourse(string term, int year, string department, string courseNumber)
    EditCourse(string term, int year, string department, string courseNumber, Course NewValue)
    DeleteCourse(string term, int year, string department, string courseNumber)
    GetSectionsByCourse(string term, int year, string department, string courseNumber)
    getMajorsThatRequireCourse(string term, int year, string department, string courseNumber)
    GetCoursesByDepartment(string term, int year, string department)
    GetCourseNamesByDepartment(string term, int year, string department)
    GetDepartments(string term, int year)
    GetMajorOutcomesSatisfied(string term, int year, string department, string courseNumber)
    GetCoursesByCoordinator(string term, int year, string coordinatorEUID)