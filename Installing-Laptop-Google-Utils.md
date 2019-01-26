## Working with Google Cloud from Your Laptop

Everyone seems to be using Apple laptops so these instructions will related to Apples although this is possible on both Windows and Linux setups. So first go to [this link](https://cloud.google.com/sdk/docs/quickstart-macos) which is Google's source of information for accessing the project's cloud resources via the Terminal. This is useful for syncing files and folders remotely and locally. Some of the code we are likely to run can be done locally whereas more aggressive work will probably need to be done on a Google cloud instance. Make sure that you have Python installed on your laptop. This is typically installed by default. Some of the newer Macs have Python version 3 installed and if you have Anaconda or [Miniconda](https://conda.io/en/master/miniconda.html) and are managing Python that way these instructions should still apply. Get the 64 bit tools:


[[https://github.com/steviep42/immport/blob/master/images/mac_641.png]]

After downloading this file do the following:

     $ cd Downloads
     $ gzip -dc google-cloud-sdk-231.0.0-darwin-x86_64.tar.gz | tar -xvf -
     $ cd google-cloud-sdk
     

     # Next ssh into the Amazon server. As mentioned previously 
     # this address might change over time
