This MajorOutcome class is part of an API for managing educational majors and their outcomes. It represents a major outcome (e.g., Outcome 1, Outcome 2) and includes properties such as the outcome's ID, name, description, and collections of related entities like Majors and CourseOutcomes.

    MajorOutcome(): Constructor for MajorOutcome class, initializes Majors and CourseOutcomes collections.

    MajorOutcome(string Name, string description): Constructor for MajorOutcome class with parameters for name and description.

    AddMajorOutcome(): Adds a new MajorOutcome to a specific major for a given term and year.

    GetMajorOutcome(): Retrieves a specific MajorOutcome for a given major, term, year, and outcome name.

    EditMajorOutcome(): Edits a specific MajorOutcome for a given major, term, year, and outcome name.

    DeleteMajorOutcome(): Deletes a specific MajorOutcome for a given major, term, year, and outcome name.