Welcome to the Protractor_Ionic wiki!

## Install Node LTS 8.9.1 (current version)

### 1. by NVM (Node Version Manager)
    sudo apt-get install curl
    curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.6/install.sh | bash
    nvm ls-remote
    nvm install 8.9.1
    nvm use 8.9.1

## Create Ionic Project

### 1. Install Ionic
    npm install -g ionic cordova

### 2. Create the Ionic project 
    ionic start myIonicProject

### 3. Select a _'super'_ layout to start project
![super layout](https://raw.githubusercontent.com/wiki/ahemenson/Protractor_Ionic/super_layout.png)

## Install the Protractor and dependencies

### 1. Install the Protractor on Ionic Project
    npm install protractor --save-dev

### 2. Install the Webdriver Manager on Ionic Project
    npm install webdriver-manager
    npm install webdriver-manager --save-dev

### 3. Install the Jasmine
    npm install jasmine --save-dev

### 4. Install the jasmine-spec-reporter
    npm install jasmine-spec-reporter --save-dev

### 5. Install ts-node
    npm install ts-node --save-dev

### 6. Install the Connect
    npm install connect --save-dev

### 7. Install @types/jasmine
    npm install @types/jasmine --save-dev

### 8. Install @types/node
    npm install @types/node --save-dev

![dependencies](https://raw.githubusercontent.com/wiki/ahemenson/Protractor_Ionic/dev_dependencies.png)

## Configure the Protractor

### 1. Create the _'protractor.conf.js'_ file

![protractor conf](https://raw.githubusercontent.com/wiki/ahemenson/Protractor_Ionic/protractor_conf.png)

### 2. Create the folder _'e2e'_ on root directory

### 3. create the file _'tsconfig.json'_ inside of the e2e folder

![tsconfig json](https://raw.githubusercontent.com/wiki/ahemenson/Protractor_Ionic/tsconfig_json.png)

### 4. Create the folders _'specs'_ and _'page-objects'_ inside of the _'e2e'_ folder

![po and specs](https://raw.githubusercontent.com/wiki/ahemenson/Protractor_Ionic/page_objects_and_specs_folders.png)

### 5. Create the file _'app.e2e-spec.ts'_ inside of the _'specs'_ folder

![app_e2e_specs](https://raw.githubusercontent.com/wiki/ahemenson/Protractor_Ionic/app_e2e_specs.png)

### 6. Create the file _'signUp.po.ts'_ inside of the _'page-objects'_ folder

![signUp_po](https://raw.githubusercontent.com/wiki/ahemenson/Protractor_Ionic/signUp_po.png)

### 7. Create the file _'signUp.spec.ts'_ inside of the _'specs'_ folder

![signUp_spec](https://raw.githubusercontent.com/wiki/ahemenson/Protractor_Ionic/signUp_spec.png)

## Start Webdriver and Run Protractor 

### 1. sudo webdriver-manager update
### 2. webdriver-manager start
### 3. protractor
















