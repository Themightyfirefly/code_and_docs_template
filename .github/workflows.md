The .github directory includes all information that relates to GitHub functionality. 

Mind the difference between Git and GitHub.
- Git: The version control application that runs on your local machine
- GitHub: The service provider that hosts your Git Tree online and provides functionality like workflows

## Workflows

A workflow is a sequence of actions that are executed by a GitHub runner. A workflow is triggered by the in the workflow defined events.

For example, to build and deploy the Hugo documentation the following steps are required:

- Get the repo (The runner runs in a clean environment, they initially don't have your code)
- Install all dependencies (other applications needed to build Hugo, just like doing it on the local machine)
- Install Hugo
- Build the raw documentation to get a web page
- Store the built web page (basically just a bunch of HTML files)
- Deploy the web page (make GitHub actually host the files as a proper webpage)