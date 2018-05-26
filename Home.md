Welcome to the curso-android-educacionit-repaso-clase3 wiki!

Para la importación inicial del proyecto, tuve en cuenta lo siguiente:

https://stackoverflow.com/questions/37093723/how-to-add-an-android-studio-project-to-github

    Go to root folder.
    git init

    Create .gitignore txt file in root folder. Place these content in file.

    *.iml
    .gradle
    /local.properties
    /.idea/workspace.xml
    /.idea/libraries
    .idea
    .DS_Store
    /build
    /captures
    .externalNativeBuild

    git add .

    git remote add origin https://github.com/username/project.git
    git commit - m "My First Commit"
    git push origin
