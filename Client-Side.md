# BAM Phoenix in Angular 4
## Overview 
Previous iterations of BAM Phoenix utilized this repo to house both the API as well as the AngularJS portion. Please note that one of the requirements of 1712-Steve batch, we rebuilt the AngularJS portion into an Angular 4 module. It is now integrated into the janus-webapp repo as 1 module.

## Location of BAM Angular 4

The BAM Angular 4 portion is located in the [janus-webapp](https://github.com/revaturelabs/janus-webapp) repo. If it was not merged into master branch of the janus-webapp, it is on the `1712-bam-master` branch.

## Additional Libraries and Modules
- PrimeNG v4.3.0
  - CalendarModule
  - DragDropModule
  - OverlayPanelModule
  - ScheduleModule
- NgxPagination v3.0.3

The PrimeNG library is **required** to stay at version 4.3.0 because the janus-webapp utilizes Angular 4. The most recent version of PrimeNG utilizes Angular 5. You may version up once janus-webapp has been upgraded to Angular 5.

## CSS Styles
The current janus-webapp uses panels for styling. This has been removed on Twitter Bootstrap v4 in favor of cards. Which achieve a very similar styling of janus-webapp's panels. 
 
![panel](images/panel.png)

![card](images/card.png)