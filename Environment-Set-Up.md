# Downloads
1. Download and install node.js
1. Download and install Visual Studio Code
1. Download and install Postman

# Firebase (Backend & Database)
1. Browse to https://firebase.google.com/
1. Click “Go to console”
1. Click “Add a project”
1. Click “Develop” “Functions”
1. Click “Get started” “Continue” “Finish”
1. Open Command Prompt >
1. > npm install -g firebase-tools
1. > firebase login
1. Sign-in into Google account
1. > cd desktop
1. > mkdir {name_of_project}-functions
1. > cd {name_of_project}-functions
1. > firebase init
1. Choose “Functions: Configure and deploy Cloud Functions” “Use an existing project” “{name_of_project}” “JavaScript” “No” (to ESLint) “Yes” (to install dependencies with npm) 
1. Open project in VS Code with > code .
1. Click “functions” “index.js”
1. Uncomment helloWorld function (shortcut ctrl+k+u)
1. > firebase deploy
1. On Firebase Functions Dashboard, copy the Trigger https:// address
1. Open Postman and “Send” with the previous https:// address
1. On Firebase click on “Create database” “Test” “Northamerica North-East” (for Montreal)
1. On Firebase “Start collection” complete 

