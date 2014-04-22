#Description
ScheduleME is an application that small businesses can use to create and send schedules to their employees. The user can log in to the application with Google in order to use it. Once the user is logged in, he or she can begin making a schedule for his or her employees. Upon login, a calendar is displayed with the current month up at the top. The user can move to a different month via arrows on the right and left side of the calendar, though moving to a month before the current month is not allowed. When the user clicks on a day, the view zooms into that day and populates a list of employees and a list of times. Initially, the list of employees is empty, but a form at the bottom of the page allows for creating new employees, which automatically appear in the employee box upon submission. The user can the select an employee by clicking on the employee's name. Once an employee is highlighted, the user can click on the times on the right, once for the start time and once for the end time. Doing so creates a rectangle the same color as the employee's name to represent a shift, which spans from start time to end time. Once the user has finished scheduling employees, he or she can save and send the information to the server and to the employees via email.


#Database Schema
![https://www.dropbox.com/s/vz9mlcl0abbm779/DataStructures.png](https://www.dropbox.com/s/vz9mlcl0abbm779/DataStructures.png)
#Future Work
Many new features could be added to the ScheduleME application:
* We would like to implement an interface that allows for sending schedules via text in addition to email
* Allow for shift persistence between sessions(we're already very close)
* Allow for employee persistence between sessions(we're very close on this as well)
* Create a separate interface for employees to be able to log on and look at their schedules
