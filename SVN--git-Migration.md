# Obtain SVN login credentials
If you don't know the SVN login, check subversion manager on the subversion server.

Start VisualSVN Server. In the left-hand menu, click **Users**. Right-click any of the usernames and choose **Set Password...**.

# Checkout the SVN project

In File Explorer, navigate to a clean workspace. Right-click in the white area and select **TortoiseSVN**->**Repo browser**. Enter the URL to your SVN Server. Once TortoiseSVN opens, find your project in the left-hand menu. Right-click the project and select **Checkout**.

# Configure the SVN project

Navigate to the workspace (parent folder of the checked out project), run this command:

subgit configure https://url.to.svn.server:8443/svn/your-project

This will set up an empty .git folder for your project.

# Add authors

subgit needs to keep track of the project authors to mirror the commit history.

Enter the SVN repo and do `svn log` to see the commit history. Copy all the unique usernames and save them.

Navigate to the file: [your project].git -> subgit -> Authors. Fill it with the usernames from the SVN history in this format: `xXXXX01 = xXXXX01 <xXXXX@example.com>`

If need be, you can look up the users' identities on Azure DevOps.

# Import the SVN project

Run this command:
`PS D:\repos> subgit import https://sv256.svea.local:8443/svn/kronan`

# Push the project to Azure DevOps

In Azure DevOps: Create a new project with the correct project name. Click Repos in the left menubar. Obtain the git set-origingit  string, which should look something like this:
`git remote add origin https://xxxxxxxx@dev.azure.com/xxxxxxxxx/Organization-Name/_git/Project-Name`

Finally, do `git push mirror`.

Now we're done!