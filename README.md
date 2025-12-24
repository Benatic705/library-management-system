Functions Description
main()

Displays the main menu

Takes user choice

Calls appropriate functions based on selection

Controls overall program flow

addBook()

Accepts book details from the user

Stores book records in a binary file (library.dat)

Sets initial book status as Available

displayBooks()

Reads all book records from the file

Displays them in a formatted table

Shows Book ID, Title, Author, and Status

searchBook()

Searches for a book using Book ID

Displays book details if found

Shows error message if book does not exist

issueBook()

Issues a book if it is available

Changes book status to Issued

Updates the record in the file

returnBook()

Returns an issued book

Changes book status back to Available

Updates the record in the file

Book::addBook()

Member function of Book class

Takes input for book ID, title, and author

Book::displayBook()

Displays details of a single book

Used while listing or searching books

Book::getBookID()

Returns the book ID

Used for searching, issuing, and returning books

Book::issued()

Checks whether the book is currently issued

Returns true or false

Book::issueBook()

Marks the book as issued

Book::returnBook()

Marks the book as available

✅ Example README Usage

You can paste this under a heading like:

## Functions Description
