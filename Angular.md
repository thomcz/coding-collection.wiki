# Angular
## Install
- install [node js and npm](https://nodejs.org/)
- install [angular cli](https://angular.io/tutorial/toh-pt0#install-the-angular-cli)
```
npm install -g @angular/cli
```
## Project Creation
Create new project "my-app"
```
ng new my-app
```
Go to project folder and launch
```
cd my-app
//open, opens webbrowser on localhost:4200
ng serve --open 
```
## Editor
### [Visual Studio Code](https://code.visualstudio.com/docs/nodejs/angular-tutorial)
```
cd my-app
code .
```
## Coding
### Create Component
creates a new folder, src/app/somename/ and generates the three files of the SomenameComponent
```
ng generate component somename
```
### Create Service
Generates skeleton AppService class in src/app/app.service.ts
```
ng generate service app
```
### [Material Design](https://material.angular.io/)
### Helpfull
- [Sharing Data among Components](https://angularfirebase.com/lessons/sharing-data-between-angular-components-four-methods/)

## Debuging
[Debuging with IntelliJ](https://blog.jetbrains.com/webstorm/2017/01/debugging-angular-apps/)

## Tutorial 
- [Tour of Heroes](https://angular.io/tutorial)
- [Flugsuche](https://jaxenter.de/angular-2-tutorial-typescript-43074)

## @Input 
[using Behaviour Subject](https://scotch.io/tutorials/3-ways-to-pass-async-data-to-angular-2-child-components#toc-solution-3-use-rxjs-behaviorsubject)

## [Proxy to BE server](https://angular.io/guide/build#proxying-to-a-backend-server)