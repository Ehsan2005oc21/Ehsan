A small command-line program written in Go. Users can register and log in, and all accounts are stored in a local SQLite database.

Assignment (task2-session6)
<As u asked us to create a login app using a password and username.

Features:
Menu with three options: Login, Register, Exit.
Register with a username, an email, and a password.
Login with a username and a password.
Passwords are stored as bcrypt hashes, never as plain text.
The password is hidden while you type it.
A wrong username or wrong password gives the same message: try again login fail.
Usernames are unique. Registering the same username twice is rejected.
The program stops cleanly when the input is closed (Ctrl+D or the end of a pipe).
Requirements
Go 1.21 or newer (check with go version)
Internet connection the first time, to download the dependencies
Run
bash
go run .
go.mod and go.sum are already in the repository, so there is no need to run go mod init. If Go complains about missing packages, run go mod tidy once.

The database file users.db is created automatically on the first run, in the folder where you start the program.

How it works:
initDB opens users.db and creates the users table if it does not exist.
register reads the fields, hashes the password with bcrypt and inserts the user. A duplicate username is reported separately, and any other database error is printed as it is.
login finds the user by username and compares the typed password with the stored hash using bcrypt.CompareHashAndPassword.
SQL queries use? placeholders, so user input is never pasted into the SQL text (this prevents SQL injection).

What I did in this task:

Here, we use a database file to save our users, and if we register a user, it will be saved in that file 
And to connect my database to the main file, I used AI because I don't know how to do that.

