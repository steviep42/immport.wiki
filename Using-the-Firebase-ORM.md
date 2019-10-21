This is an overview of what is involved in creating Firebase collections using one of the Google Firebase ORMs found at https://pypi.org/project/firebase-orm/ It appears to be fairly straightforward and should allow for creation of collections and sub collections on Firebase. There are some procedural issues that must be attended to such as creating a project within the Google console although that can also be created as you create the database. It can be a bit confusing. 

## Managing Projects

Login to Google Cloud and proceed to the Firebase console associated with your account. The URL, at least as of right now, is https://console.firebase.google.com/ This is a fairly straightforward method of creating a new database (albeit it a NoSQL one). Just click the the "+" icon to create a new database. 

[[https://github.com/steviep42/immport/blob/master/images/gfb.png]]


So this will prompt you to select an existing project which is Google's way of encapsulating activity into an administrative entity for accounting and grouping. This is not a container like a "docker" image. It's just administrative. You can see here that I've created a project called **orm-test-example** under which I want to create a Firebase database. You could also create a new project here if you wanted. After the process has completed you will be taken to the Firestore console for the project. You will need to download the .json file that will let you access it via Python from your desktop or laptop. From the console you would hit the **Settings** wheel, then select **Users And Permissions*, and then **Service Accounts**. Note that the bottom of the screen is a button that says **Generate New Private Key** which you should push. 

[[https://github.com/steviep42/immport/blob/master/images/createproj.png]]


You can work with existing projects as long as you have the necessary credentials in the form of a .json file that the Python firebase-admin package uses to establish a programmatic connection. You can see here that I've already created a project called "orm-test-example".


## Creating A New Project

If I wanted to create a new project I would just hit the down area next to the project name and select "New Project" in the upper right. Should you choose this route then supply a name to complete the creation. Once the process is completed you will be prompted to hit a "continue" button which will take you to the Firebase console for your project.

[[https://github.com/steviep42/immport/blob/master/images/projcomplete.png]]


