# Welcome to the JTworkspace wiki

**nodejs cheat sheet**
 
list all containers:
docker ps -a
stop all containers:
docker kill $(docker ps -q)
remove all containers
docker rm $(docker ps -a -q)
remove all docker images
docker rmi $(docker images -q)

fetch and run the latest docker image for npm projects:
docker run -it -v [REPLACE_WITH_LOCAL_PATH_TO_PROJECT_ROOT]:/webapp --dns 192.168.5.10 -p 3000:3000 --name dev dockerhub.alea.ca/npm-modules/docker_images/npm_puppeteer:latest bash

docker kill dev
docker rm dev
docker exec -it dev bash
 Start and login to the docker image, navigate to the project folder ( ex: "cd /webapp/cas_code_base_template/" ) and run: 

Install Node.js also installs npm 

	node –version
	node –v 
	npm –v   npm version
	npm run win:build
	npm install or npm i
	npm install -g npm - to update npm version
	npm i flow-bin@0.63.1 – update to this version
	npm run dev 
	npm test or npm run test – run tests locally
	npm run documentation 
	npm install –g documentation
	npm run win:test:coverage:flow – failed
	npm test:ci   - continuous integration
	npm I –g cypress   --- Install cypress

 

WAMPserver 
copy all the build contents (downloaded from GET Build(artifacts.zip)) from GIT(https://git.alea.ca/npm-modules/cas_code_base_template)  –extracted to here(D:\projects\cas_canvas_test\www\build) and paste in the WWW directory (D:\wamp64\www)
On the Icon – click on local host will run in the browser. Needs couple of refreshes on the browser or paste the link in chrome.
http://localhost/cas-tests/build/

es6 javascript  
es6 has classes –es5 does not have classes.
Compile es6 java file in es5
Webstorm or Visual studio code – to write js tests
Webstorm runs on karma

android:watch –automatically run the test , don’t need wait 
On Android device Emulator:
On the GIT command prompt
	adb
	adb devices  -- verify a physical device is connected
	select a mobile device 
	
On one GIT cmd prompt 
	appium – required if running Unit tests on emulator or device

On Another GIT cmd prompt
	npm run test:android 
	npm run test:head –shows on the chrome  browser



Setting Env Variables:
ANDROID_HOME
ANDROID_SDK


After setting env variable – Can restart a cmd prompt or can do it on the AS.

Shortcut on the Android studio  Go to File Invalidate Caches/Restart  Just Restart.


Jasmine & Es6 java scripts

Updates to package.json 
git config --global core.autocrlf true
update the terminal to use GIT bash :
File preferences settings Integrated Terminal 
Add the following : 

{"terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe",
 "terminal.integrated.shellArgs.windows": ["--login","-i"]
}



Note : Always Good to use with login integrated.




Cypress: 

Very similar to karma 

Just install cypress
	npm i –g cypress

need to run dev always to run cypress

	npm run dev
Cypress dashboard has all the info regarding the test . 
	Can get screenshots while running tests
	Can ssh to the server and add new txt(deck.txt ) to the server while running tests .
	We can access the elements using win.game.btn_spin.emit(“click”);
	”pointerdown” for mobile & “click”  for desktop 
let clickEvent = this.mobileUtils.isMobile ? "pointerdown" : "click";
if else statement in one line –meaning --  if it is mobile do “pointerdown” or else “click “


