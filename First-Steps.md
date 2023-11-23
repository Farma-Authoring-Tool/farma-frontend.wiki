# How to Install?
To start its development it is necessary to clone the project

### 1. Fork Farma Frontend repository
Visit [github.com/Farma-Authoring-Tool/farma-frontend](https://github.com/Farma-Authoring-Tool/farma-frontend) and fork it.

### 2. Clone project:

Use the commands below to clone the project.

with ssh configuration in git:

    $ git clone git@github.com:Farma-Authoring-Tool/farma-frontend.git

otherwise

    $ git clone https://github.com/Farma-Authoring-Tool/farma-frontend.git

### 3. Access the project folder
Access the cdms folder:

    $ cd farma-frontend

### 4. Install the Dependencies:

We need to specify the host and port in vite.config.js in order to work with the Docker.

    $ docker-compose.yml

    $ docker compose up --build --no-recreate -d

    $ docker compose exec farma yarn install

    $ docker compose exec farma yarn run dev


### 6. Started 

    $ docker compose up -d

    $ docker compose exec farma yarn run dev

Access 'localhost:8000' to view the index screen

## Developing your contribution to the Project:

### 1. Update the Development Environment

it is necessary to ensure that the development is starting with the updated codes and the main branch, for this the checkout and pull is performed

    $ git checkout main

    $ git pull

### 2. Specify your Contribution

Visit [Farma-Authoring-Tool/projects](https://github.com/orgs/Farma-Authoring-Tool/projects/1) and choose an issue from the backlog to develop, or create a new task and turn it into an issue

* The title of the issue should be used as issue_description
* The number of the issue should be used as issue_number


### 3. Create the Branch
after these first steps it is necessary to create the branch where the development will be carried out, to name this branch it is necessary to follow the project standards.

Choose the appropriate type for your contribution and create a new branch following the [BesBest practices for Developingt practices for Developing](https://github.com/Farma-Authoring-Tool/farma-api/wiki/How-to-contribute-to-the-FARMA%3F) guidelines.

    $ git checkout -b github_user/issue_number/type/issue_description

### 4. Develop your code

Develop the chosen issue carefully, as your code will be linked with your github account, ensuring that everything works correctly.

It is important to remember that your code will be reviewed by other developers, so it is essential that it is clean and well organized.

## Run test

### 1. Start the Tests Container

**Note**: Docker must be running and the terminal must be open in the farma-api project folder.

    $ docker compose run --rm farma yarn add -D eslint

    $ docker compose run --rm farma yarn lint

at the end of development, before committing and pushing, it is necessary to run the tests below



## Sending Pull Request

Pull Request (PR) is created after development to submit a request to add contribution to the main repository, this PR will be submitted to other developers for review for approval.

### 1. Add all changes
     
    $ git add .

### 2. Commit your code
Commit your code using the commit pattern following the [Best practices for Developing practices for Developing](https://github.com/Farma-Authoring-Tool/farma-api/wiki/How-to-contribute-to-the-FARMA%3F) guidelines.
 $ git commit -m "type(project): description"

    $ git commit -m "type(project): description"

ex: git commit -m "feat(api): exemple description"

### 3. Push your contribution
Send your contribution to your repository

    $ git push -u origin your-branch

### 4. Create the PR at Github

Fill the templates ans see the Github Actions to check if all tests pass.