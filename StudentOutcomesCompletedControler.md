This class is responsible for managing student outcomes completion data. It includes methods for getting student outcomes completed for a specific section and setting student outcomes completed for a section. 

GetStudentOutcomesCompleted() Gets student outcomes completed for a specific section and converts the data to a model format before returning it.

SetStudentOutcomesCompleted() Sets student outcomes completed for a specific section based on the data provided in the request body. It converts the incoming dictionary data to a list of StudentOutcomesCompleted objects and then sets the outcomes completed for each major mentioned in the dictionary.