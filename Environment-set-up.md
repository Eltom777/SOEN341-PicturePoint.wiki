# Downloads
1. Download and install node.js
2. Download and install Visual Studio Code
3. Download and install Postman
4. Browse to https://firebase.google.com/

# Firebase (Backend & Database)
5. Click “Go to console”
6. Click “Add a project”
7. Click “Develop” “Functions”
8. Click “Get started” “Continue” “Finish”
9. Open Command Prompt >
10. > npm install -g firebase-tools
11. > firebase login
12. Sign-in into Google account
13. > cd desktop
14. > mkdir {name_of_project}-functions
15. > cd {name_of_project}-functions
16. > firebase init
17. Choose “Functions: Configure and deploy Cloud Functions” “Use an existing project” “{name_of_project}” “JavaScript” “No” (to ESLint) “Yes” (to install dependencies with npm) 
18. Open project in VS Code with > code .
19. Click “functions” “index.js”
20. Uncomment helloWorld function (shortcut ctrl+k+u)
21. > firebase deploy
22. On Firebase Functions Dashboard, copy the Trigger https:// address
23. Open Postman and “Send” with the previous https:// address
24. On Firebase click on “Create database” “Test” “Northamerica North-East” (for Montreal)
25. On Firebase “Start collection” complete 

