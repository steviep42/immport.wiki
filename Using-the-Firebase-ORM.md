This is an overview of what is involved in creating Firebase collections using one of the Google Firebase ORMs found at https://pypi.org/project/firebase-orm/ It appears to be fairly straightforward and should allow for creation of collections and sub collections on Firebase. There are some procedural issues that must be attended to such as creating a project within the Google console although that can also be created as you create the database. It can be a bit confusing. 

This page is something of a repetition of [this page](https://github.com/steviep42/immport/wiki/Google-Firebase) here on the Wiki but I wanted to put everything in one place to avoid cross referencing things too much. Also, the more I experiment with the Google Cloud Console, I find short cuts and quicker ways to do things. 

## Creating a Firebase Project Database

Login to Google Cloud and proceed to the Firebase console associated with your account. The URL, at least as of right now, is https://console.firebase.google.com/ This is a fairly straightforward method of creating a new database (albeit it a NoSQL one). Just click the the "+" icon to create a new database. 

[[https://github.com/steviep42/immport/blob/master/images/gfb.png]]


So this will prompt you to select an existing project which is Google's way of encapsulating activity into an administrative entity for accounting and grouping. This is not a container like a "docker" image. It's just administrative. You can see here that I've created a project called **orm-test-example** under which I want to create a Firebase database. You could also create a new project here if you wanted. 

[[https://github.com/steviep42/immport/blob/master/images/createproj.png]]


## Getting The Keys To Your Project

Once the process is completed you will be prompted to hit a "continue" button which will take you to the Firebase console for the newly created project. To access it programmatically, you will then need to download the .json file that will let you access it via Python from your desktop or laptop. From the console you would hit the **Settings** wheel, then select **Users And Permissions*, and then **Service Accounts**. Note that the bottom of the screen is a button that says **Generate New Private Key** which you should push. 

[[https://github.com/steviep42/immport/blob/master/images/projcomplete.png]]

You will be prompted once again to generate the key which will then be downloaded to your local hard drive. Keep this safe:

[[https://github.com/steviep42/immport/blob/master/images/gk.png]]

