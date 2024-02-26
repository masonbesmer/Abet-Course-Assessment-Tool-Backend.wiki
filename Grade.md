The Grade class provides functionality for managing and retrieving grades for specific sections of courses in a university database. It includes methods to set grades for a section (SetGrades) and to get grades for a section (GetGrades). The class stores information such as the major, number of students who received each grade (A, B, C, D, F, W, I), and the total number of students. These methods allow for the efficient management and retrieval of grade data within the university's system.

    Grade(): Default constructor for the Grade class.

    Grade(A, B, C, D, E, F, W, I, Total): Constructor for the Grade class that initializes the Major, A, B, C, D, F, W, I, and TotalStudents properties.

    public static async Task SetGrades(term, year, department,  courseNumber, sectionNumber, grades): Static method that sets the grades for a specific section. It checks the validity of the input parameters, retrieves the semester, course, and section from the database, and then updates the grades for that section.

    GetGrades( term, year, department, courseNumber, sectionNumber): Static method that retrieves the grades for a specific section. It checks the validity of the input parameters, retrieves the semester, course, and section from the database, and then returns the grades for that section.