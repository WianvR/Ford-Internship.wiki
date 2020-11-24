### Check Software Version
    TypeScript: tsc -v
    Nodejs:     node -v
    Angular:    ng version
    Git:        git --version

### Install Angular
    Install old version: npm install @angular/cli@7.3.9
    Update to current:   ng update

### Create App
1. Navigate to directory where project will be housed
2. Run the following command to open an app template in the new folder

    ng create (folder-name)
3. Navigate to new folder

    cd (folder-name)
4. To run application. (leave terminal running)
    
    ng serve
5. Open browser to localhost:4200
6. Open folder in VScode.

    Navigate to src->app->app.component.ts and app.component.html
7. Delete everything from html file. 

    Replace with h1>{{title}}</h1
    
    This will run only the title set in the .ts folder as a h1 header.
8. Within 'export class AppComponent{}' modify the title variable to Hello World.
9. Save both files, browser will automatically update.

### Commit and Push to GitHub
1. In the app directory run.

    git init
2. Check if any files have been staged to commit.

   git status
3. Stage the files.

   git add -A
4. Check the files are staged using command from (2), to remove file.

    git reset (file.extension)
5. Use the following to commit the staged files and leave a meaningful message.

    git commit -m "msg here"
6. Check the log of commits.

    git log
7. Before pushing the files to repository, ensure you have the most recent versions.

    git pull repository-name branch-name
8. If current.

    git push repository-name branch-name