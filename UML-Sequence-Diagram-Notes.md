OBJECTS: Driver, CSVReader, Flight, Member, Airline

1. Driver gives reader file URL
2. Reader opens the CSV file at the URL given
3. Reader skips the appropriate amount of lines in the file
4. Reader delimits 2 lines and gives them to a Flight
5. Flight constructs itself based on the data in these lines
6. Reader takes created Flight and adds it to a collection
7. Reader gives the collection to Driver
8. Driver gives reader second file URL
9. Reader opens the CSV file at URL given
10. Reader skips the appropriate amount of lines in the file
11. Reader delimits 1 line and gives it to a Member
12. Member constructs itself based on the data in these lines
13. Reader takes created member and adds it to a collection
14. Reader gives the collection to Driver
15. Driver gives both collections to the Airline