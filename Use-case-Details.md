# Use Case Name: Search jobs
## Actor: Registered User
### Description:
 
* login to the account. In case of a new user, create an account first.
* Can search jobs with type, location, salary, and organization/institution, then will show the related jobs accordingly to search section.
* Can apply for jobs and post reviews.

### Exception:
   
* No database connection.
* No result found. 
* Required page not found.
* Need to log in again.

### Precondition:
 
* Need to have an account.
* Need to login to the account first.
* Need to know the privacy policy.
* Need to know the English language to understand the instructions. 

### Post Condition:

* Post update successful – Search result has successfully shown.
* Post update unsuccessful – Stay on the same page showing an error message to the user.
* Exception – Stay on the same page if possible.  


# Use Case Name: Update Profile
## Actor: Job-seeker

### Description
* User has to provide mandatory information such as school, university, cgpa etc)
* User has to upload a profile photo
* User can consult a HELP section while in the process.

### Exception
* No database connection
* Profile is black
* Profile page is not found
* Need to log in again

### Pre-Condition
* User has to register to create a profile. 

### Post-Condition
* If successful, display success message & show the created profile on the profile page
* If unsuccessful, display error message if User input unsupported data type


# Use Case Name: Create job Post
## Actor: Company
### Description:
 
* login to the account. In case of a new user, create an account first.
* Can write a post to the text section/upload pictures.
* Update the post. It will show the posts/pictures to the newsfeed.
* Bank post not allowed. Have to write/upload something.
* Can add a picture and include caption but may decrease the picture resolution. 
* Can delete the entire post including pictures and caption.


### Exception:
   
* Blank post section.
* No database connection.
* Required page not found.
* Need to log in again.
* Attached file missing.

### Precondition:
 
* Need to have an account.
* Need to login to the account first.
* Need to know the privacy policy.
* Need to know the English language to understand the instructions. 

### Post Condition:

* job Post updates successful – The post/picture has successfully updated to the newsfeed.
* job Post update unsuccessful – Stay on the same page showing an error message to the user.
* Exception – Stay on the same page if possible.  

# Use Case Name: Delete Post

## Actor: Registered User

### Description:
* login to the account first.
* Can delete previously updated posts including pictures and captions.
* Can’t restore the deleted posts/pictures.     
                                
### Exception:
   
* This post/picture has already been deleted.
* Can’t find the post/picture.
* No database connection.
* Required page not found.
* Need to log in again.

### Precondition:

* Need to login to the account first.
* Have to post/upload something before delete.
* Need to know the English language to understand the instructions. 

### Post Condition:

* Post update successful – Post/picture has successfully deleted.
* Post update unsuccessful – Stay on the same page showing the error message.
* Exception – Stay on the same page if possible.  



  

# Use Case Name: Login
## Actor: Registered Users
### Description:
* Registered Users have to enter their username and password and captcha for security purposes.

### Exception:

* Invalid username
* Invalid password
* Incorrect captcha
* User account must be exists
* User is already logged in

### Precondition:

* Users have devices that support internet service.
* Users have an internet connection.
* Users are familiar with web browsing and can interact with websites.

### Postcondition:
* Successful: Users can Log in
* Unsuccessful: Due to server error or heavy traffic, users can’t open the web page after signing up or getting logged in.
* Exception – Stay on the same page if possible.  

# Use Case Name: Reset password
## Actor: Registered Users
### Description:
* Registered Users forget their password and have to reset it. A reset link will be sent to the email.

### Exception:
* Invalid email
* New password criteria doesn’t meet
* User account must exist.

### Precondition:
* Users have devices that support internet service.
* Users have an internet connection.
* Users are familiar with web browsing and can interact with websites.
* Users have to enter this valid registered email

### Postcondition:
* Successful: Registered Users change the password
* Unsuccessful: Due to server error or heavy traffic, users can’t open the web page after signing up or getting logged in.
* Exception – Stay on the same page if possible.

# Use Case Name: Logout
## Actor: Registered Users
### Description:
* The user clicks on “Logout” and their session is terminated. “Successfully logged out“ will pop up on the screen.

### Exception:    
* No database connection
* Required page not found


### Precondition:
* Users have devices that support internet service.
* Users have an internet connection.
* Users are familiar with web browsing and can interact with websites.
* Users have to be logged in

### Postcondition:
* Successful: User is logged out.
* Unsuccessful: Due to server error or heavy traffic, users can’t open the web page after signing up or getting logged in and logged out.
* Exception – Stay on the same page if possible.  

# Use Case Name: post review
## Actor: Job seeker
### Description:
 
* login to the account. In case of a new user, create an account first.
* Can write a post to the text section/upload pictures.
* Bank post not allowed. Have to write/upload something.
* Can delete the entire post including pictures and caption.


### Exception:
   
* Blank post section.
* No database connection.
* Required page not found.
* Need to log in again.
* Attached file missing.

### Precondition:
 
* Need to have an account.
* Need to login to the account first.
* Need to know the privacy policy.
* Need to know the English language to understand the instructions. 

### Post Condition:

* Review Post updates successful – The post/picture has successfully updated to the newsfeed.
* Review Post update unsuccessful – Stay on the same page showing an error message to the user.
* Exception – Stay on the same page if possible.  


