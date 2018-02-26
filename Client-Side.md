# BAM Phoenix in Angular 4
## Overview 
Previous iterations of BAM Phoenix utilized this repo to house both the API as well as the AngularJS portion. Please note that one of the requirements of 1712-Steve batch, we rebuilt the AngularJS portion into an Angular 4 module. It is now integrated into the janus-webapp repo as 1 module.

## Libraries and Modules added into janus-webapp
- PrimeNG v4.3.0
  - CalendarModule
  - DragDropModule
  - OverlayPanelModule
  - ScheduleModule
- NgxPagination v3.0.3

The PrimeNG Library *must* stay are version 4.3.0. This is important because the janus-webapp is using angular 4 instead of 5.