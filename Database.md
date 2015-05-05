# About Database

Our database was created in mySQL and accepts mySQL statements to filter. [You can view a diagram here](https://drive.google.com/file/d/0B1x3q3JholjQaThPd21xdDBocjA/view?usp=sharing).

### Users

The Users table holds all relevant information for a user to sign up for the website that cannot be edited. If the user is a student they will also add their department, a resume, and whether or not they are a graduate student (all editable information). Passwords are hashed and stored in a separate table

### ResearchOp

The ResearchOp table holds all relevant information that a student would need to see to decide on interest in an opportunity. All of this information is provided by the professor during the creation of the research opportunity.

### Department

The Department table holds the ID and name of a department at SMU as well as the ID of an institution to be connected to the institution table (Ex:Institution = Lyle, Department = CSE).

### Applicants

The Applicants table shows which students have applied to which research opportunities by way of holding the IDs of both.
