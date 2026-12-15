# COBOL.
My daily programming practice, coding exercises and solved problems

# NOTES TO REMEMBER.
COBOL Level Numbers and Their Meanings
Level numbers define the hierarchy and organization of data items in COBOL.

LevelNO     Meaning
01	        Declares a record or the highest-level group item.
02–49	      Declares group items or elementary items within a hierarchy.
66          Used for the RENAMES clause to give an alternative name to a group of dataitems.
77	        Declares an independent elementary data item that does not belong to a group.
88	        Declares a condition name associated with an existing data item.

Important rules:
1. Level numbers determine the parent-child relationship between data items.
2. A lower numerical level number represents a higher position in the hierarchy.
3. Sibling items have the same level number and share the same immediate parent.
4. A group item can contain other group items and elementary items.
5. An elementary item contains an actual data description, usually with a PIC clause.
6. Level 77 is used for independent variables and cannot contain subordinate items.
7. Level 88 defines a condition name and does not allocate separate storage.

Concept	                        Remember
Parent group	                  Contains subordinate data items.
Child group	                    Belongs to another group.
Sibling groups	                Have the same immediate parent.
Elementary item	                Stores an individual data value.
Independent variable	          Does not belong to a group.
Group item	                    Organizes related data items together.
