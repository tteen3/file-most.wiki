Welcome to the file-most wiki!
// ==========================================
// Xojo Basic Example
// Variables, condition, loop, button, SQLite
// ==========================================

// Variables
Var name As String = "John"
Var age As Integer = 25

// Condition
If age >= 18 Then
  MessageBox("Hello " + name + "! You are an adult.")
Else
  MessageBox("Hello " + name + "! You are under 18.")
End If


// Loop
For i As Integer = 1 To 10
  MessageBox("Number: " + i.ToString)
Next


// SQLite Database
Var db As New SQLiteDatabase
db.DatabaseFile = SpecialFolder.Documents.Child("mydata.sqlite")

If db.Connect Then

  // Create table
  db.SQLExecute( _
    "CREATE TABLE IF NOT EXISTS Users (" + _
    "Name TEXT, Age INTEGER)" _
  )

  // Insert user
  db.SQLExecute( _
    "INSERT INTO Users (Name, Age) VALUES ('" + _
    name + "', " + age.ToString + ")" _
  )

  MessageBox("Database saved successfully.")

Else

  MessageBox("Could not connect to database.")

End If