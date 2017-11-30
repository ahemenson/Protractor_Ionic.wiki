Welcome to the Protractor_Ionic wiki!

## Install Node LTS 8.9.1 (current version)

### 1. by NVM (Node Version Manager)
    curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.6/install.sh | bash
    nvm ls-remote
    nvm install 8.9.1
    nvm use 8.9.1

## Create Ionic Project

### 1. Install Ionic
    npm install -g ionic cordova

### 2. Create the Ionic project 
    ionic start myIonicProject

### 3. Select a "super" layout to start project
[https://drive.google.com/file/d/1Qmq8lY4oZlKC1NHFKAxwHnW7Wdyw8kMC/view?usp=sharing](Example)

### 4. First view on the project
    cd myIonicProject
    ionic serve

## Install the Protractor and dependencies

### 1. Install the Protractor on Ionic Project
    npm install protractor --save-dev

### 2. Install the Webdriver Manager on Ionic Project
    npm install webdriver-manager --save-dev

### 3. Install the Jasmine
    npm install jasmine --save-dev

### 4. Install the jasmine-spec-reporter
    npm install jasmine-spec-reporter --save-dev





