# 1 Introduction

***

## 1.1 Purpose
Blood Donation is considered as one of the most valuable contribution for medical industry, when a patient loses blood a blood transfusion must be done in-order to save the life of the patient. But in the present though there are so many donors who are willing to donate blood there is no such mechanism to keep touch with the donors and to inform them when there is a need.As a result many patients are dying in scarcity of Blood.So this project is for presenting a platform that enables a blood seeker to search for a donor who can donate blood. 

## 1.2 Document conventions
A recipient(who is in emergency to get blood from any source) can find out a specific blood type(available blood groups are A+, A-, B+, B-, O+, O-, AB+, AB-) by this application. There are available group of blood in our stock(here one can check out of distinguished donors and availability) which will be donated by healthy and physically stable donors (who are cordially interested to donate blood). One can search (the way to find out) to get blood using the location map (the place where blood is needed) and blood group. The recipient will be notified(after checking) with needed information. Every information about donors and stock will be updated (change of any information) dynamically. Donors also provide the active status(available or not). One can also review(statements) a donor.

## 1.3  Intended Audience and Reading Suggestions:
### Audience:
 This document is mainly intented for general public who seek for blood.People of all classes will can use this document.People who are not well off,they can get benifit from this document because it's a non profitable document. 3 main audience are: 
1.Admin
2.Donors 
3.Acceptors

### Reading suggestions: 
The rest of the SRS contains product scope,documentation,overall description such as(Product perspective, Product functions, User classes & characteristics,Operating environment, Design & implementation,User documentation, Assumption & Depenencies),External interface requirements,System features,Non functional requirements etc.These all are organized step by step.A specific sequence is maintained to organize the document.First of all,for our software remain a homepage which gives basic idea about our software.It's contain some information about it's perpective.Different sections for different purpose.Firstly an user must register and login to become a donor.He/she can update his/her previous information.Anyone can search donar base of blood group and current location.

## 1.4  Product Scope
### Short description:
This software designed mainly for managing blood easily basis of blood group and current location.It's specially it is a non profitable software which helps poor people most.

### Benifit:
        1.Blood procurement.
        2.Blood safety.
        3.Blood and blood component production.
        4.Blood and blood component storage and distribution.
        5.Blood transfusion managemnt.
        6.Routine blood transfusion.
        7.Emergency issue of blood.
        8.Management of returned and unused blood units.
        9.To provide online information flow for the management of blood donors and recipients.


### Objective and goals:
To manage people blood easily and free cost. "Save human's life" it's main vision.No people have to suffer for blood in their emergency situation,this is it's main objective.


### Corporate goals:
To increase the useability of this software.Though it a non profitable software,if any organuzation which is related with this software can join with its database scema.

### Scope:
1.The specification builds on the experience of users of IT technology in blood transfusion that is currently available and inform both connecting for health and commercial companies producting hardware and software.<br>
2.Transfusion for special requirements(for example,cytomegalovirus seronegative blood,irradiated blood or antigen negative blood).<br>
3.Emergency issue of blood.<br>
4.Management of returned unused blood units.





# 2 Overall Description

***


##  2.1 Product Perspective 

The importance of blood is  undeniable for a patient that has a need of blood in his/her body. Though there are a lot of people that wants to donate blood but there is no such platform for the donors to be able to know who is in need of blood .So  This new system allows solving this problem and it will create a practical and efficient way of communicating with Donors, Recipients and blood donation organization.<br>

The following are the main features that are included in our ‘Blood For Life’ system:<br>

* **Create splendid workable profile:** 
Our system provides to create profile with donor’s blood group, age, gender, location, active status ,phone number ,mail and also last donation date. So any blood explorer can find his or her required blood by only searching blood group or location.

 * **Searching blood with location:** In general system , the relatives of patient often search blood by blood group ,but their required blood doesn’t place in that needful area. By our ‘Blood For Life” system,  the blood acceptor can easily find the profile of blood donor in that particular location.
*  **Directly interaction with donor:** Our system provides the donor’s identity in their profile by phone number and email. So a blood seeker can easily interact with the donor by phone call or any other medium. So they can make discussion about their need.
 * **Unlimited stock:** In our system, donor can create their profile by themselves, so their will be unlimited profile of donor’s to give blood. So , blood seeker can find blood in a spontaneous way.
* **Notifications:** Donors can update their location, age or phone numbers in the profile. When a blood explorer search for a particular blood group, but cannot find, then there will be a notification to the seeker when blood is available. Also, if a user change their location, but   forget to update it, there will be notification to change user’s location if our system get access of the location of that particular device.   
 * **Efficient Security System:** Our system protect the data of donors in the background . So nobody can misuse  the details of the donors.
* **Help and Feedback:** In our ‘Blood For Life ’ system , the recipients can give any comments of the blood donor’s of their morality. Donor’s can hide or show the comments.
***


## 2.3 User Classes and characteristics:<br><br><br>
**System Owner:** Management Team.<br><br>
**Users:** Administrators: has full privilege on the system's functions <br><br>
**Donor Users:** can create  profile and update information in the profile.<br><br>
**Blood Seeker Users:** Can search profile and reviews the donors.<br><br>
**Blood Seeker Users with profile:** Can  create ,search or update profile and reviews the donors<br><br>

***



 ## 2.4 Operating environment:
Users can access to the system at any time by maintaining an acceptable speed. Also the connections to the servers will be based on the attributes of the user like his location and server will be working 24X7 times.

**Software Interface:** 
1.Operating System:Windows10  or Android .
2. JAVA development toolkit.
 
**Hardware Interface:** Hardware requirements will be same for both parties which are as follows: Processor: Dual Core
 RAM: Minimum 4 GB in windows and 2 GB in Linux.  Hard Disk: 32-bit version of Windows 10, at least 16 GB and for  64-bit version of Windows 10, at least 20 GB hard disk.
**Mobile version:** 
The absolute minimum requirements for Android is required originally a 200 MHz processor, 32 MB of RAM, and 32 MB of storage

## 2.5 Design and Implementation Constraints<br>
There are some constraints which cost more for the system. If those constraints can overcome then this whole system will perform best. They are –
1.	 IOS app and windows app.
2.	 Information flow or data flow can be controlled and more effective.
3.	 Java can be used for more security and animation.
4.	 No donor is available.
5.	 Wrong update or information.
6.	 Systematically errors.
7.	 Mistakes of searching.

## 2.6 User Documentation:
Tapping search button recipient can identify available donors in provided location. He can also check donors in stock and know him/her observing their profile and reviews by previous recipients. A donor can also change his information.



