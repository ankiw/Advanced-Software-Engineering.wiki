1. Create REST services for CRUD operation in MongoDB 

  This is my Rest Service Which i have created for mongodb

  [[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/rest.png]]


2. Use this REST services and create Web Application which should have following features: 
 -User can sign up or login 

  Below is my signup page for registering new user
  [[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/registerpage.png]]
   
  Below is my Login Page for the registered user.

 [[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/loginpage.png]]

  
 New user are entering details on registration Page

[[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/enterdetails.png]] 

  
 -After signup/login, in next page display all the users and details of user 

In mongdb the registered user details is showing below:

[[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/accountcreateonmongodb.png]]



Here also we can see the details of the user.

[[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/updateaccount.png]]





 -Provide options for update or delete user data 

Now i am updating the details of the user.
I have changed the Last name of the user from W to Wankhede.


[[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/updatemlab.PNG]]

[[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/updatedsuccessfully.png]]



Deleting the user.
[[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/deleteaccount.png]]

[[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/deletedsuccesfully.png]]


3. Deploy your application on to Amazon instance and share the URL.

3.1 After Signin to console we need to choose elastic beamstack


[[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/AWS1.png]]


3.2 Create new application


[[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/AWS3.png]]


3.3 Create new enviorment and choose tomcat as your platform


[[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/AWS5.png]]


3.4 Application get deploy to AWS and generate URL


[[https://github.com/ankiw/Lab-Assignment-ASE/blob/master/LAB10/Documentation/AWS6.png]]


3.5 URl will be getting generated

http://assignment10.2pset3b38v.us-west-2.elasticbeanstalk.com


