Cypress: 

Is very similar to karma 

Just install cypress
* npm i –g cypress

need to run dev always to run cypress

* npm run dev
Cypress dashboard has all the info regarding the test . 
* Can get screenshots while running tests
* Can ssh to the server and add new txt(deck.txt ) to the server while running tests .
* We can access the elements using win.game.btn_spin.emit(“click”);
	”pointerdown” for mobile & “click”  for desktop 
let clickEvent = this.mobileUtils.isMobile ? "pointerdown" : "click";
if else statement in one line –meaning --  if it is mobile do “pointerdown” or else “click “

