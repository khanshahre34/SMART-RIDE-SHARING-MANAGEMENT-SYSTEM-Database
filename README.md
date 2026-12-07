# SafeRide — HCI working web prototype

## Run in VS Code
Extract SafeRide.zip, open the SafeRide folder in VS Code, and open index.html in a browser. Alternatively use the Live Server extension. No npm packages or backend required.

## Demonstration
1. Passenger: enter destination, offer fare, optionally choose female driver preference, compare offers and review sample driver documents.
2. Accept an offer, note PIN, mark arrival, try incorrect PIN then correct PIN.
3. Complete ride, record simulated payment and rating, view My Rides.
4. Submit a harassment report or simulated SOS. Switch to Admin, open Reports and resolve it.
5. Review sample verification, contrast mode, keyboard navigation and Help & HCI.
6. For fare negotiation: create another request without female-driver preference, switch to Driver, send a counteroffer, return to Passenger and accept it.

## Scope
Frontend-only provisional academic prototype. Role switching is a demo control, not authentication. Data stays in this browser. No live GPS, actual booking, real identity verification, external messaging, actual payment or emergency dispatch. English interface. Use fictional data only. Survey results have not yet been received; revise after analyzing actual responses. No guarantee of marks or complete accessibility compliance.

## HCI evidence and usability test
Help & HCI maps Nielsen's ten heuristics, Fitts's law, Hick's law, Gestalt grouping and accessibility to features. Give participants tasks: book a ride, find driver verification, negotiate, retry incorrect PIN, report harassment, cancel a ride, find receipt and navigate with keyboard. Record success, time, errors, assistance and feedback. Do not fabricate results. Compare before/after changes after actual testing.

## Verification
JavaScript syntax checked with Node.js. Full interactive browser testing and formal accessibility evaluation remain to be done.
