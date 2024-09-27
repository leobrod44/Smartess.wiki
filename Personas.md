The Smartess smart-home ecosystem contains 3 crucial devices that will be referenced frequently in this document: 

**The hub**: this is the physical smart home device that is installed in units

**The mobile app**: this is an app that allows users to control their smart home system (turn lights off/on, change heating). 
This mobile app is the middleman between the hub and the user (most often the person living in the unit)

**The web app**: This is what our team is in the process of developing. This website is meant to be used by the owners of units or management organizations to view an aggregation of important information about their units, as well as manage issues and announcements. 


There are 3 main types of users that are involved with the entire Smartess ecosystem, each of them have their own sub-permission levels. The 3 main usr types are
1. Hub users : The person managing their the smart home system directly, **through the Smartess mobile app**
2. Organization user: The people in a company/organization/group that manage projects in with smartess system are present **through the smartess web app**
3. Employee user: Smartess company employees **through the smartess web app**



# 1) Hub Users
Within the Hub user category, there are multiple sub- permission categories. These include:

* **Owner**: The owner of a unit. This owner will have access to the web app in order to view crucial information about his/hers units. Each smart-home hub must have one owner **Should a unit not be owned,** but a hub exists in it, **then an employee user would be considered the owner**, until an owner comes in and the ownership of the hub is then relinquished to the owning individual.
The most likely use case for this role is the owner of a condo that is renting to someone else. Though, it is possible for an owner to live in his/hers own unit as well.

* **Hub Admin**: This role represent the admin of a hub system, meaning it is a mobile app user. This individual has elevated permissions in which it can manage access to the mobile app for others (i.e give others control over their smart home system), and see who is connected to their smarthome. **As of now, this user will NOT have access to the web app**. However, keep in mind that it should be possible for one user to be both owner and admin of a hub (and this is what it is going to be in most cases). A use case for the example above would the owner of a condo that lives in the condo which has a smartess system (not renting his unit out).


* **Hub Basic users**: A basic user is someone who has access to the basic functionality of the mobile app. For example, a guest invited into the home that can access the smart home system to change the lights, but does not have admin privileges to add or delete other users.**As of now, basic user will NOT have access to the web app**. A use case for the example above would be a friend (basic user), staying in someone's home (admin user) for a week. The main resident of the home (admin user) can add the friend (basic user) to his system so the guest can turn off/on the lights, and the resident of the home (admin) can then remove the friend once their stay at his home is over. The friend has minimal access to the app


# 2) Organization users 
Within the **organization users**, there are **multiple sub-permission categories**. These include: 

* **Owner/master**: The owner or master user in an organization (could be CTO or building manager, but there is only 1). This person should be able to see all buildings with our system, and the status of all hubs in these buildings. They will have an access based on the projects in their organizations

* **Admin organization**: An admin, can create and delete basic users, as well as give them admin privileges. This person should see all buildings within the system, and the status of the buildings. They will have an access based on the projects in their organizations that have been assigned to them by the master.

* **Basic organization**: Basic user can also view the buildings within the system- based on the projects assigned to them. They do not have any creating or deleting privileges.




# 3) Employee users:
* These are Smartess employees. They should be able to do pretty much anything that is possible to do in the backend. Eventually, there will be discussion about creating a general view of all of the Smartess networks of hubs.






***
# Owner user Persona


**not finished yet - gonna make pretty**

**Owner user Bob**

* Bob is an owner user which is part of organization A that has smartess services installed in his condo unit. 
* Bob is wants to rent his condo because he leaves to Florida for the winter and lists his condo on Airbnb. 
* John rents Bob's condo in which Bob uses the mobile application to assign John to basic user permissions. 
* John can now interact with the smart hubs through the use of the smartess mobile application. 
* John can use the mobile app to to change the lights, but does not have admin privileges to add delete new basic users (guests). 
* Mary comes to visit John, Bob adds Mary to the list of basic users through the mobile application (Bob has admin privileges on the mobile app)
* Bob would like to see the status of the smart home devices and if there are any services requests while John is staying in his condo. 
* Bob logs into the web application an manages service request. 
* Bob closes a service request since it has been fixed. 
* John ends it stay in Bob's condo, and Bob removes his smartess privileges through the mobile application. 


**Renter user**
* Organization A has smartess services installed within their rental condo units.
* Larry wants to rent an appartment throught organization A. 
* A smartess employee provides Larry with basic user permissions. 
* Larry can use the mobile app to to change the lights, but does not have admin privileges to add delete new basic users (guests). 
* Larry's lease ends,the smartess employee removes Larry's smartess privileges through the mobile application. 






# Organization user Persona

**Organization user (Master)**

* Organization A that has smartess services installed throughout two condo properties, Condo A and Condo B that houses 10 condos units equally. 
* Organization A assigns Suzy to the Condo A project. 


**Organization user with admin permissions**

**Organization user with basic permissions**

# Smartess internal user Persona

**Employee user**



