# Use case

### Use case diagram: 
![](https://scontent-cai1-1.xx.fbcdn.net/hphotos-xfl1/v/t34.0-12/12736346_10201301189609765_1464741522_n.jpg?oh=51fa0c9f7df93c140c43081c76dab62a&oe=56CB8B1E)


### Use case description:

* **Sign up**. (includes login)  

   Pre conditions: None.	

  1. Open home page. 
  2. Non-member clicks sign up button. 
  3. A new page will open and non-member will fill the form. 
  4. After filling the form non-member will click create account (submit), and then automatically go back to home page.
  5. Include login.  

   Post conditions: Now a member.  
  
  

* **Login**. (includes upload)  

   Pre conditions: Must be a member (has a valid user name and password).  

  1. Open home page. 
  2. Member will fill the form (name and password) and then clicks login button.
  3. A new page will open (the profile page for the member) 
  4. Include upload.  

   Post conditions: None.
  
	
* **Upload**. (includes pdf file)  

   Pre conditions: Has to be a member.  

  1. Member clicks Upload button. 
  2. A new page (new upload page) will open and member will fill the name of the file and click browse button to attach file.  
  3. After that member will click save (submit)
And then automatically go back to profile page.
  4. Include pdf file.  

   Post conditions: A file is uploaded.  


* **Pdf file**. (includes slides, delete)  

   Pre conditions: Has to be a member, has to have pdf files.  
	
  1. In table that contains all pdf that has been uploaded, member can click on delete button to delete the pdf file in front of the button. 
  2. When member clicks on pdf file name it will open a new page containing pdf slides.
  3. Include slides and delete.  

   Post conditions: None.



* **Slides**. (includes show, comment)  

   Pre conditions: Has to be a member, there has to be uploaded files.  
	
  1. Member can post a comment by filling comment field and then click add new comment.
  2. Member clicks on show next to the specified slide. 
  3. Also member can upload a file by clicking on upload button and will automatically go to new upload page. 
  4. Include show and comment.

   Post conditions: None.  
	.

* **Show**. (includes Slide)  

   Pre conditions: has to be a member, there has to be uploaded file, the slides of the uploaded file turned to images.  

  1. A new page will open contains the specified slide in a large scale.
  2. Include slide.  

  Post conditions: None.  


* **Slide**. (includes like, comment, next, previous)  

   Pre conditions: Has to be a member, there has to be uploaded file, the slides of the uploaded file turned to images.  
	
  1. Member can post a comment by filling comment field and then click add new comment.
  2. Member can like the slide clicks on like under the slide.
  3. Member can go to next slide by clicking on Next and automatically go to the next slide.
  4. Member can go to previous slide by clicking on Previous and automatically go to the next slide.
  5. Also member can upload a file by clicking on upload button and will automatically go to new upload page.  
  6. Include like, comment, next and previous.  

   Post conditions: None.  
	.
