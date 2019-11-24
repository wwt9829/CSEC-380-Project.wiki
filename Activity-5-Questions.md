- **Provide a link to the test cases you generated for this activity.**

[Travis CI Build #221](https://travis-ci.org/wwt9829/CSEC-380-Project/builds/616189545)

- **How would you fix your code so that these issues were no longer present?**
  + Create a variable instead of having the cursor.execute raw sql. 
  + Create a variable for the username so it is not put in the middle of two '
  + Re-implement the salt 
  + Do not send an error message to the wrongpassword.html page

- **What are the limitations, if any that, of the SQL Injection issues you’ve included?**
  + A malicious hacker would not be able to directly log in using OR '1'='1
  + For blind injection, the hacker will not be able to see if their username or password is incorrect. 
