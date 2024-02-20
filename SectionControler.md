This class is responsible for managing sections of courses. It includes methods for adding a section, getting a section, getting the assistant assigned to a section, editing a section, editing comments for a section, deleting a section, adding an assistant to a section, removing an assistant from a section, and getting sections by instructor or assistant.

AddSection() Adds a section to a specific course.

GetSection() Gets a section by term, year, department, course number, and section number.

GetSectionAssistant() Gets the assistant EUID from a section if the assistant is assigned to the section.

EditSection() Edits the existing sections by searching for them and replacing their values.

EditComments() Edits comments for a section.

DeleteSection() Deletes a section.

AddAssistantToSection() Adds a pre-existing assistant to a section.

RemoveAssistantFromSection() Removes a pre-existing assistant from a section.

GetSectionsByInstructor() Gets sections by instructor EUID.

GetSectionsByAssistant() Gets sections by assistant EUID.