# Turvatest

## XSS Attacks
Inserted Javascript code is not executing in our project.

* Registration with javascript code included in username

![](http://i67.tinypic.com/2drw2vp.png)
* Here we can see that javascript code is inserted in the username, but was not executed by browser because ReactJS escaping strings and malicious javascript before displaying.

![](http://i65.tinypic.com/2edccq1.png)

## SQL Injection
SQL Injections won't work, because we are using Spring JPA and Object-Relational Mapping - which means we don't have to write SQL statements ourselves, but define objects and create secure SQLs in the background of Spring.

Here is some examples that Injections won't work.

Siin on mõlemad näidet, et Injections

![](http://i65.tinypic.com/2nm0vba.png)

![](http://i65.tinypic.com/246ufl4.png)

![](http://i63.tinypic.com/ei8220.png)

![](http://i66.tinypic.com/23kys74.png)


## DDoS attacks.
DDoS attacks are real because we cant controll them programmatically, for this type of attack, we need to use hosting-provider features like traffic filtering.
