Retaining some of its functions under offline scenarios is a core feature of Phoenix. 

For this GSoC, I met several milestones with regard to Progressive Web Applications.

- [x] M3.1 Wrap Phoenix into a shell-app following Google best practices
- [x] M3.2 Test PWA compatibility with Lighthouse
- [x] M3.3 Cache file metadata from ownCloud into the browser cache
- [x] M3.4 Detect when user goes offline and show warning banner
- [x] M3.5 Reconcile changes when network connection comes back
- [x] M3.6 Test offline metadata scenarios

The goal is that when a user goes offline in his browser, he could still execute actions like browsing through files. Once network is re-established, the application will reconcile the changes in the browser cache with the server, offering non destruptive work environment for the end user. 