# Marathon Website
## Project Description

### Team Members:
* Qi Zhang
* Shiyu Wang

### APIs: We plan to use a weather API in this project to allow users search weather condition.
* Weather API, we will choose one from them:
  1. MeteoGroup Region: https://www.programmableweb.com/api/meteogroup-region
  2. Cheap Weather: https://www.programmableweb.com/api/cheap-weather
``
### Description
>In this project, we are going to make a web application for marathon users. Since most of marathon websites are complicated and not mobile friendly, we plan to make a clean, free and mobile friendly web applications for all marathon athletes, organizations and volunteers to register and plan marathon events.  
Therefore, the potential human users for our application are:
1. Organizations
2. Athletes 
3. Volunteers
> Because the basic functions of this web applications will be posting events, registering events and sharing results, we will have domains such as:
1. Organization
2. Athlete
3. Volunteer
4. Events
> Hence, for different users, they will need different functions:
* Organizations will need functions to post events, edit events and delete events. Moreover, they will be able to view athletes and volunteers’ profiles.
* For athletes, they will have their personal profile to track any events they joined or about to join. Also they can follow organizations. And they can search and register any events posted by organizations.
* Volunteers are similar to athletes that can search and register events which need them. And they have their profile to show their upcoming events. They can follow organizations too.
* After basic users, there will be administrators who have ability to ban users, events or organizations. They may also have ability to view all users and events. Also, they can directly create user. 
* Moreover, visitors who haven’t register yet have limit functions to only search events with no detail.  
> So, the relations between human users and other users are connected by events: 
* Organization post events and provide some limitations. 
* Volunteers and athletes will be able to register these events after administrator check it. 
> Furthermore, the relationships between human and domains are similar:
* Athletes and volunteers can register or cancel events
* Organization can post, edit or cancel events
* Administrators can verify events, ban users or events.
* Everyone will be able to read news and advertisements.   
> Lastly, domain objects have relationships:
* Many to many:
  1. Event have many athletes
  2. Event have many volunteers
  3. Athletes have many events
  4. Volunteers have many events
* One to One:
  1. One User has one profile.
* One to Many
  1. One organization has many events
  2. One athletes can register many events
  3. One volunteer can register many events

