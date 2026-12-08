# SafeHer Ride — HCI prototype
Women-first ride booking, with safety for all participants. Academic frontend only. No actual identity checks, emergency dispatch, GPS, SMS, authentication or payments. Use fictional data only. The role selector is a demonstration switch, not access control. The preapproved sample drivers are fictional fixtures; the separate driver registration workflow requires approval before accepting requests. Location updates are manually simulated. Trusted contact monitor is local to the same browser, not a remote link.

## Run
Extract ZIP, open folder in VS Code, install Live Server, right-click index.html > Open with Live Server. No dependencies. Use one browser profile. Help & HCI > Reset demo data clears the sample session.

## Demo sequence
1. Passenger > Safety Center > Add contact (e.g. Demo Sister).
2. Home > enter destination, select female-only option if desired, keep automatic sharing checked, find drivers, view profile and accept offer.
3. Switch to Trusted Contact workspace to see the shared booking. Return to Passenger, simulate arrival and enter the displayed PIN. Try a wrong PIN first.
4. Simulate location updates; check Trusted Contact monitor. Try route deviation, check-in, SOS (demo only), report and pause sharing. Re-enable if desired.
5. Simulate destination arrival, save demo payment and rating. Sharing ends.
6. Driver > Registration > complete eight fictional evidence checks > Submit. Admin > Verification > Review documents > Approve. Driver can go online and accept eligible new requests. Admin > Reports reviews demo incidents.

## HCI evidence and user testing
See Help & HCI for Nielsen's ten heuristics and additional principles. Test tasks: add contact; book female-only ride; identify vehicle and verification details; recover from wrong PIN; find SOS; pause sharing; complete trip; submit driver checks. Record success, time, errors, assistance and user comments. Ask users to rate ease, clarity, perceived safety, control and satisfaction on a 1–5 scale. Do not fabricate responses. Compare findings to survey and revise design. Accessibility features include keyboard focus, labeled fields, high contrast toggle and reduced motion; formal accessibility conformance not assessed.

## Verification status
JavaScript syntax checked with Node. Browser automation attempted but environment blocked local navigation; end-to-end testing remains pending. Real safety features require secure backend, consent-based sharing, identity verification services, authenticated roles, data protection and operational emergency response.
