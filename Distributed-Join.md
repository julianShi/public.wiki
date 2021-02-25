# Design Meetup History Pages - Distributed Join

We want to design two read-only pages 

- My registered meetup events - with paging

```
timestamp   name
------------------------
2020-08-07 Reading
2020-09-08 Fishing
2020-10-09 Hiking
```

- Attendees to a meetup -- with paging

```
name
---------------
Alice
Bob
Tina
```

The table schema are defined as follows

```sql
CREATE TABLE User (id int, name varchar(255));
CREATE TABLE Event (id int, name varchar(255), time timestamp);
CREATE TABLE Registration (userId int, eventId int);
```

The traditional approach to generate the two views are using the "join" queries as follows, if the three tables are in the same database. 

```sql
select timestamp, name from event join registration on event.id = registration.eventId 
    where registration.userId = ${myId}
    order by event.timestamp desc limit ${pageSize} ${offset};

select user.name from user join registration on user.id = registration.userId
    where registration.eventId = ${eventId}
    order by user.name asc limit ${pageSize} ${offset};
```

However, in distributed senario, the data are generated from different databases

```java
interface RegistrationService {
    // select * from registration where userId = ${userId} order by ${orderBy} limit ${pageSize} ${offset}
    public List<Integer> getEventsOfUser(Integer userId, String orderBy, int pageSize, int offset);
    // select * from registration where eventId = ${eventId} order by ${orderBy} limit ${pageSize} ${offset}
    public List<Integer> getUsersOfevent(Integer eventId, String orderBy, int pageSize, int offset);
}
interface UserService {
    public List<User> getUsers(List<Integer> ids);
}
interface EventService {
    public List<Event> getEvents(List<Integer> ids);
}
```

The solution is to use the sub-queries to replace the JOIN queries. 

```java
public List<Events> getEvents(Integer userId, String orderBy, int pageSize, int offset) {
    List<Integer> eventIds = registrationService.getEventsOfUser(userId, orderBy, pageSize, offset);
    return eventService.getEvents(EventIds);
}
public List<User> getUsers(Integer eventId, String orderBy, int pageSize, int offset) {
    List<Integer> userIds = registrationService.getUsersOfEvent(eventId, orderBy, pageSize, offset);
    return userService.getUsers(userIds);
}
```


