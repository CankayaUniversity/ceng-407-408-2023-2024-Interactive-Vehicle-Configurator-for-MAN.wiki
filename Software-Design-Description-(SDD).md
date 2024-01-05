# 1. Introduction
## 1.1. Purpose
> The primary purpose of this SDD is to provide a detailed blueprint for the development team, elucidating the design considerations, architectural decisions, and technical specifications necessary for the successful implementation of the Interactive Vehicle Configurator. It aims to bridge the gap between the high-level requirements outlined in the SRS and the practical design aspects, ensuring a coherent and effective development process.
## 1.2. Scope
> The scope of the "Interactive Vehicle Configurator for MAN" project is defined by its commitment to providing an innovative and user-centric solution for streamlining the vehicle ordering process. This section outlines the specific boundaries and objectives of the project, encapsulating its reach and intended impact. This complete SDD will contain the general definition and features of the project, design constraints, the overall system architecture and data architecture, and a brief explanation about.
## 1.3. Definitions And Acronyms, Abbreviations
TERM | DEFINITION
-- | --
Data-flow diagram | A data flow diagram is a graphical representation used to visualize the flow of data within a system, showing how data enters, is processed, and exits the system.
Activity Diagram | A flowchart showing how one activity leads to another activity.
Entity Relationship Diagram | An Entity-Relationship Diagram (ERD) is a visual representation of entities and their relationships to each other, typically used in database design to illustrate how data elements are connected.
KSW | Kundensonderwunsch (Customer Special Request)
Gatung | Area or Components of the vehicle.
Software Design Description | A description of software created to facilitate analysis, planning, implementation, and decision-making.
Database | A structured collection of information or data that is often saved electronically in a computer system.
IEEE | Institute of Electrics and Electronics Engineering
Admin | It is the user who manages, updates and recommends changes to the configuration options in the configurator system.
Super-Admin | It is the user who reviews, approves or rejects the changes proposed by the admin and assumes the overall configuration management of the system.
Customer | It is the end user who can customize the tools in the Configurator system and export these customizations to the eCON system.
## 1.4. Motivation
> The motivation behind the development of the "Interactive Vehicle Configurator for MAN" project lies in addressing the evolving needs and expectations of users involved in the vehicle customization and ordering process.
As users ourselves, we recognize the challenges faced by customers and dealers in the traditional vehicle ordering methods, particularly in navigating intricate free-text requests within the eCON system. The motivation for creating this Interactive Vehicle Configurator is fueled by the aspiration to revolutionize and enhance the entire vehicle ordering experience.

# 2. System Overview
## 2.1. Functionality
> Through an user-friendly interface, buyers may visualize and choose from a variety of car components and features with the configurator. It offers a complete digital platform that makes it simple for customers to browse through a variety of personalization options for various car models.
> * Key functionalities include:
>    * **Interactive Customization:** The color, interior features, and extra equipment are just a few of the things that users can interactively select and alter to make their own car.
>    * **Real-Time Visualization:** The car with chosen changes is displayed by the system, providing real-time visual feedback.
>    * **Integration with eCON System:** The configurator is seamlessly integrated with the existing eCON system, ensuring data consistency and streamlined processes.
## 2.2. Target Users
> The "Interactive Vehicle Configurator for MAN" system is designed to cater to the following user roles, each with distinct access levels and capabilities within the system:
> * **Costumers**: 
> The configurator system's main users are its clients. They are either private individuals or company representatives wishing to buy and personalize cars. Customers can choose the models, features, and customizations of their vehicles directly from the system. They are able to export the final customization data to the eCON system for processing and view their setups in real time.
> * **Admins**:
> Users with advanced access known as administrators are in charge of the configurator system's configuration options. They have the right to change, add, or delete items and features in accordance with what's available right now and the inventory. Administrators are in charge of ensuring that the configuration data is current and accurate and communicate with the system via a specific management interface.
> * **Super-Admins**:
> Super-Administrators are the system's most privileged users. They examine and approve changes made by Administrators and are in charge of maintaining the configurator system's general integrity. In addition to being able to carry out all administrative tasks, super-admins can also verify and approve configuration changes to make sure they adhere to company guidelines and standards.
## 2.3 Compatibility and Accessibility of Systems
> * **Web-Based Platform:** Using web browsers to access, this platform ensures widespread accessibility without requiring specific software.
> * **Cross-Device Functionality:** Designed to work well on a range of devices, such as tablets, laptops, and desktop computers, this feature guarantees a unified experience across several platforms.

## 2.4 Integration and Data Management
> * **Data Integration:** The system integrates with MAN’s central databases and the eCON system for real-time updates on vehicle options, availability, and pricing.
> * **User Management:** Features admin and Super-Admin roles for effective user and order management.

## 2.5 Advancements over eCON
> * **Enhanced User Experience:** In comparison to the conventional text-based eCON system, the configurator provides a more user-friendly and captivating experience.
> * **Error Reduction:** Errors and miscommunications throughout the ordering process are less likely when there is visual representation and guided customization.
> * **Efficient Order Processing:** Simplifies and improves the efficiency and user-friendliness of the car ordering process.

3. System Architecture 
3.1. Design Approach 
3.1.1. Activity Diagram
3.1.1.1. Select Custom Part
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Interactive-Vehicle-Configurator-for-MAN/assets/138588642/b879f043-4dd9-486f-aab0-3eca2ed86f44)
3.1.1.2. Delete Custom Part
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Interactive-Vehicle-Configurator-for-MAN/assets/138588642/bf72f6f7-1fce-4a14-885e-200b5b3c9b45)
3.1.1.3. Update Custom Part
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Interactive-Vehicle-Configurator-for-MAN/assets/138588642/1654f80c-51ce-485b-b5a3-1a35919dd92d)
3.1.1.4. Add Custom Part
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Interactive-Vehicle-Configurator-for-MAN/assets/138588642/b63f0030-3a16-4a98-95b6-a35c54a23141)
3.1.1.5. Approve Changes
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Interactive-Vehicle-Configurator-for-MAN/assets/138588642/56a4805e-7490-4c5f-9396-0e7f62a17fb8)

