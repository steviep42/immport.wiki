This is an overview of what is involved in creating Firebase collections using one of the Google Firebase ORMs found at https://pypi.org/project/firebase-orm/ It appears to be fairly straightforward and should allow for creation of collections and sub collections on Firebase. There are some procedural issues that must be attended to such as creating a project within the Google console. 

## Managing Projects

Login to Google Cloud and proceed to the Firebase console associated with your account. The URL, at least as of right now, is https://console.firebase.google.com/ 

Then hit the "hamburger" icon to go to Firebase. At the top of the browser window you will see something like the following. Click the down arrow to create a new project if desired. You can work with existing projects as long as you have the necessary credentials in the form of a .json file that the Python firebase-admin package uses to establish a programmatic connection. You can see here that I've already created a project called "orm-test-example".

[[https://github.com/steviep42/immport/blob/master/images/dboard.png]]

## Creating A New Project

If I wanted to create a new project I would just hit the down area next to the project name and select "New Project" in the upper right. Should you choose this route then supply a name to complete the creation. 

[[https://github.com/steviep42/immport/blob/master/images/gfb.png]]


