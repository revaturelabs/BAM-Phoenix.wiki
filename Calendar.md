Jordan DeLong

The backbone of the calendar view is the schedule, a user interface component imported from the PrimeNG Angular component library. The schedule component is using fullcalendar.js, a well-documented jquery library, behind the scenes, but abstracts most direct interaction with jquery selectors away from the developer. The schedule component comes out of the box with enterprise quality styling, a wide array of customizable options for the schedule itself, multi-view rendering capabilities, and animated drag and drop functionality. By default, the schedule will render events in a lazy-load type fashion. Full Calendar's own documentation has a wonderful example of how this works in practice.
> "The calendar will only fetch events when it absolutely needs to, 
> minimizing AJAX calls. For example, say your calendar starts out in month view, in February. 
> FullCalendar will fetch events for the entire month of February and store them in its internal cache. 
> Then, say the user switches to week view and begins browsing the weeks in February. 
> The calendar will avoid fetching events because it already has this information stored."