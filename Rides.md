#Preface
While not perfect, if set up correctly the app can create cars of passengers for drivers to get members home from events. However, the app cannot currently take into account hangouts, and still need a human eye to make sure nothing too crazy happens.

#Setting Up Rides Mode
The first thing to do is set the app into Rides Mode. This will add the "Rides" option to the app in the Front Page's navigation drawer. To enable Rides Mode, navigate to the Settings page and check the "Rides Mode" checkbox.

#Adding Passengers
Passengers can be added from 2 different places: the existing contact list, or manually.

##Existing Contacts
From the Passengers tab, click the "Add Passenger From List" button. This will bring you to a checklist containing every contact currently in the contact list. Check the ones you want to include in rides and click "Submit" in the top Action Bar to mark them as passengers.

##Custom Contacts
From the Passengers tab, click the "Add Custom Passenger" button. This will bring up a form to enter all of the contacts information, though only name and address are strictly necessary for rides to function. The "Request Global Update" option can send an email to the developer account to inform the Chapter Pack's creator of the new contact. *NOTE: Custom "Global Update" emails are not yet supported. All contact information will be sent to ramonazadev@gmail.com.* The new contact will be added to the Contact List and marked as a passenger.

#Adding Drivers
Drivers can be added from 2 different places: the existing contact list, or manually.

##Existing Contacts
Drivers created from existing contacts can represent driving members themselves or driving parent of a member. From the Drivers tab, click the "Add Driver From List" button. Select the contact you want to use as a base.The Driver creation page will come up, autofilling information based on the contact base. Fill in the correct spots and click "Submit". *NOTE:If the driver of the car is not the same person as the member base (ie a parent or sibling) be sure to change the name of the car to reflect that, otherwise the app will assume that the member is driving.*

##Custom Contacts
From the Drivers tab, click the "Add Custom Driver" button. Fill in the driver's name, address, and spot count and click "Submit".

##Spots
A car's spots are the number of non-driver usable seats in the car. For example, a car with a driver seat, passenger seat, and 3 back seats has 4 spots in the app. If drivers request to take less members home, reduce their spot counts. 

#Generating Rides
The app can attempt to match members with drivers automatically using a number of different algorithms. While the quality of the generated rides improves constantly, they still require proofreading by an external source and the app developers take no responsibility for any damages resulting from bad rides.

##How To Use
From the Rides page, click the "Generate" button in the top right corner. This will bring you to the Rides Generation page. Here you can select the algorithm, cluster type, and whether or not you want all cars cleared before the app attempts to optimize rides.

##Algorithms
Here we will provide a basic description of the 4 current algorithms. Note that when a Cluster Type is selected, the algorithms use clusters instead of passengers. Note that the location of a passenger or driver is the location of their goal address, not where they are currently; otherwise every driver and passenger should have the same address.  

###Serial Arson
First the app creates a list of passengers. For every passenger, the app finds the closest driver with free spots and places the passenger in that car. The algorithm considers itself finished when either there are no more drivers with free spots or when it gets to the end of the list.

###Flamboyant Elephant
First the app creates a list of drivers. While there are still passengers without a car and there are still cars with free spots the app will go down the list of drivers and put the closest car-less passenger into that car. The app considers itself finished when there are no more passengers to pick from or no more free spots.

###Naive Hungarian
The app creates a "cost matrix" by creating a table with 1 column per driver and 1 row per passenger. Each entry is the distance between that row's passenger and that column's driver. The app then uses the [Hungarian Algorithm](https://en.wikipedia.org/wiki/Hungarian_algorithm) to assign passengers to cars.

###Cluster Matching
This algorithm can only be performed on clusters; a cluster type of "None" will result in no action. If the driver has passengers in their car already (ie one representing themself) the app will put as many people in that cluster into that car as possible. The algorithm considers itself finished when there are no more passengers in both a car with free spots and a cluster with car-less members. *NOTE: This algorithm is highly unlikely to totally complete rides alone; usually this is used to chain into another algorithm.* 

##Clusters
Clusters are used to group members whose destinations are close together. The cluster is then treated as a single block by each algorithm. Each cluster type determines how to group members in its own way.

###Snake
The snake cluster draws a circle of a constant radius around each house. If 2 circles touch or overlap then the members are considered in the same cluster. Visually, clusters are created from unbroken chains or circles.

###Lazy
The cluster's center is the location of the first contact added to it. A circle is drawn around that point. If a member is in that circle, they are added to the cluster.

###Expansionist
The cluster's center is the location of the first contact added to it. A circle is drawn around that point. If a member is in that circle, they are added to the cluster; the cluster's circle's radius then expands by the distance between the newly added member and the initial contact.

###Hungry
The cluster's initial center is the location of the first contact added to it. A circle is drawn around that point. If a member is in that circle, they are added to the cluster. The cluster's circle's center is then calculated by averaging the locations of all of the members in the cluster and the radius is calculated based on the distance to the furthest member in the cluster.