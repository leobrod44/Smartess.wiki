The Smartess smart-home ecosystem contains 3 crucial devices that will be referenced frequently in this document: 

**The hub**: this is the physical smart home device that is installed in units

**The mobile app**: this is an app that allows users to control their smart home system (turn lights off/on, change heating). 
This mobile app is the middleman between the hub and the user (most often the person living in the unit)

**The web app**: This is what our team is in the process of developing. This website is meant to be used by management organizations to view an aggregation of important information about the units they are renting out, as well as manage issues and announcements. 


There are 3 main types of users that are involved with the entire Smartess ecosystem, each of them have their own sub-permission levels. The 3 main usr types are
1. Hub users : The person managing their the smart home system directly, **through the Smartess mobile app**
2. Organization user: The people in a company/organization/group that manage projects with the smartess system use **the smartess web app**
3. Employee user: Smartess company employees **through the smartess web app**



# 1) Hub Users
Within the Hub user category, there are multiple sub- permission categories. These include:

* **Owner**:  Each smart-home hub must have one owner. **Should a unit not be owned,** but a hub exists in it, **then an employee user or organization user would be considered the owner**, until an owner comes in and the ownership of the hub is then relinquished to the owning individual. This relationship is to the HUB itself, not the unit. The hub owner does not necessarily own the unit, they are simply the person with the main access and rights to the hub. This right can be relinquished once the person moves out of the unit.  An example could be the main tenant living in the unit, they would be considered hub owner as they have the rights to who they would like to add/ remove to the hub users list. They do not use our website, but can use the mobile app to control their smartess system and manage who can use their system. **MOBILE APP USER**

* **Hub Admin**: This role represent the admin of a hub system, meaning it is a mobile app user. This individual has elevated permissions in which it can also manage access to the mobile app for others (i.e give others control over their smart home system similar to the owner), and see who is connected to their smarthome. **As of now, this user will NOT have access to the web app**. **MOBILE APP USER**


* **Hub Basic users**: A basic user is someone who has access to the basic functionality of the mobile app. For example, a guest invited into the home that can access the smart home system to change the lights, but does not have admin privileges to add or delete other users.**As of now, basic user will NOT have access to the web app**. A use case for the example above would be a friend (basic user), staying in someone's home (admin user) for a week. The main resident of the home (admin user) can add the friend (basic user) to his system so the guest can turn off/on the lights, and the resident of the home (admin) can then remove the friend once their stay at his home is over. The friend has minimal access to the app. **MOBILE APP USER**


# 2) Organization users 
Within the **organization users**, there are **multiple sub-permission categories**. These include: 

* **Owner/master**: The owner or master user in an organization (could be CTO or building manager, but there is only 1). This person should be able to see all buildings with our system, and the status of all hubs in these buildings. They will have an access based on the projects in their organizations. **EDGE CASE: This person can also simply be an individual that owns a few units, and would like to manage those minimal units. In this edge case, the user is likely the hub owner for his units, as well as the master of his "organization"**

* **Admin organization**: An admin, can promote basic users to admin users or demote admin users to basic users. This person should see all buildings within the system, and the status of the buildings. They will have an access based on the projects in their organizations that have been assigned to them by the master.

* **Basic organization**: Basic user can also view the buildings within the system- based on the projects assigned to them. They do not have any creating or deleting privileges.




# 3) Employee users:
* These are Smartess employees. Employees are responsible for setting up hubs in the units. They are also able to log into the hub and have access to all information, they are the closest the system will have to a superuser. They will have all accesses to read/write operations in the backend. 

Eventually, there will be discussion about creating a general view of all the Smartess networks of hubs exclusive to employees.




***
# Hub Owner Persona

![(Inglés)](https://github.com/user-attachments/assets/4bc533b8-048d-4fde-a81c-ce6cbd0a18c8)


***

# Organization user Persona

## **Organization Master**
 
![(Inglés)](https://github.com/user-attachments/assets/908ae710-db87-4d5a-a2ba-b3a513e3c148)


## **Organization admin**

![(Inglés) (2)](https://github.com/user-attachments/assets/fcfcc1fd-b436-4bf1-8d45-c85ab85d67f8)

## **Organization basic**
![image](https://github.com/user-attachments/assets/20aa26ee-595f-4633-9fad-0c61d322bb60)

***

# Employee User Persona

## Smartess Employee
![image](https://github.com/user-attachments/assets/03ddf99a-41c6-4855-9077-c1106eb46467)



