This section summarizes the class diagrams we used to guide the design and implementation of our Journal Entry feature. The goal is to show how the main components of the journaling system fit together and how they support the functionality in our MVP.

We focused on three main classes:

* App - the starting point of the feature
* Journal - manages the list of journal entries
* JournalEntry - represents an individual entry with its date, title, text, and mood

These diagrams helped us organize our code structure and understand how the different parts of the journaling system interact with each other.


***


**Conceptual Diagram**
The detailed class diagram shows the actual fields, methods, and relationships we implemented in the MVP. It includes data types, visibility, and the specific functionality each class provides.

<img width="1110" height="531" alt="image" src="https://github.com/user-attachments/assets/0ee6ccf0-05d1-4bdc-aab8-653d2434cf12" />


***

**Detailed Diagram**

*  **App** 
    * Serves as the main entry point of the program
    * Used to start and load the journaling feature

*  **Journal Entry** 
    * Represents a single journal entry created by the user
    * Includes the date, title, body text, and mood selection
    * Has helper methods like getDate(), getEntry(), and toString() to support the MVP

*  **Journal** 
    * Stores all JournalEntry objects
    * Provides methods to add, view, edit, and delete entries
    * Keeps track of how many entries currently exist

<img width="1092" height="495" alt="image" src="https://github.com/user-attachments/assets/34458d7e-7973-4910-b800-6961d4007624" />
