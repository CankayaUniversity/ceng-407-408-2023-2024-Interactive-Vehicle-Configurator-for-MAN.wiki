## CONTENTS
> 1. Introduction
>      * 1.2. Scope
>      * 1.3. Glossary
> 2. General Description
>     * 2.1 Product Perspective
>     * 2.2 User Characteristics
>         * 2.2.1 Users
>     * 2.3 General Constraints
>     * 2.4 Assumptions and Dependencies
>         * 2.4.1 Assumptions
>         * 2.4.2 Dependencies
> 3. Requirements Specification
>     * 3.1 External Interface Requirements
>         * 3.1.1 User Interface
>         * 3.1.2 Hardware Interface
>         * 3.1.3 Software Interface
>         * 3.1.4 Communication Interface
>     * 3.2 Functional Requirements
>         * 3.2.1 Admin Management
>         * 3.2.2 Customize Management
>         * 3.2.3 Delete Custom Option
>         * 3.2.4 Add Custom Option
>         * 3.2.5 Role Management
>     * 3.3 Use Case Diagrams
>         * 3.3.2 Use Case
>         * 3.3.2.1 Select Custom Part 
>         * 3.3.2.2 Export Choice
>         * 3.3.2.3 View Selection
>         * 3.3.2.4 Add New Custom Part
>         * 3.3.2.5 Update Custom Part
>         * 3.3.2.6 Delete Custom Part
>         * 3.3.2.7 Send For Approval 
>         * 3.3.2.8 Check User Role 
>         * 3.3.2.9 Approve Change to Database
> 4. Non-Functional Requirements
>    * 4.1 Performance Requirements
>    * 4.2  Security Requirements
>    * 4.3 Usability Requirements
>    * 4.4 Reliability and Availability Requirements
>    * 4.5 Scalability Requirements 
>    * 4.6 Compatibility Requirements
>    * 4.7 Maintainability Requirements
>    * 4.8 Extensibility Requirements

------------------
# 1. Introduction
> This Software Requirements Specification (SRS) document provides a detailed framework for the "Interactive Vehicle Configurator for MAN" project. It covers essential aspects of the configurator's functionality, the technology behind its development, and the specific usage restrictions within the SRS context.
> The configurator is designed to revolutionize the way customers and dealers interact with MAN's offerings, particularly in selecting KSWs or customer-specific requests. It allows users to access in-depth information about bus types and models, enabling them to visualize their selections with enhanced clarity. The configurator's visual aids offer a unique opportunity for customers to view and refine their vehicle choices in real-time before placing an order, thereby streamlining the decision-making process and enhancing overall user experience.
## 1.2 Scope
> The scope of the "Interactive Vehicle Configurator for MAN" project is centered around providing an innovative and user-friendly solution for vehicle customization and ordering. This configurator aims to replace the traditional method of vehicle customization, which often involves complex and unclear free-text requests within the eCON system. By introducing an intuitive and interactive platform, the configurator simplifies the process, allowing customers to visually select and customize their desired vehicles. This digital transformation in the vehicle ordering process is not only expected to enhance customer experience by providing clear, visual representations of their choices, but also aims to streamline communication between customers and MAN, reducing the likelihood of errors and misunderstandings. The configurator will offer a wide range of customizable options, including exterior and interior features, and will be seamlessly integrated with MAN's existing systems, ensuring a smooth transition and operation. This project is a significant step towards modernizing the vehicle ordering process, aligning with current technological advancements and consumer expectations.
## 1.3 Glossary
TERM | DEFINITION
-- | --
eCON | Electronic Configuration System
KSW | Kundensonderwunsch (Customer Special Request)
Gatung | Area or Components of the vehicle.
SRS | Software Requirements Specifications
User interface (UI) | The component of a software application that the user can see and interact with.
------------------
## 2.General Description
> The aim of this project is to enable customers to order the vehicles they want with the help of an easy-to-use configurator instead of free text. Thanks to this configurator, customers will be able to see the vehicles they want before placing an order. Currently, in order to make a special request for the vehicle of their choice from the eCON system, customers have to leave a message in the free text section, which can be very complicated to understand. With this project, MAN will be saved from this complex system.
## 2.1 Product Perspective
> This vehicle configurator is a cutting-edge tool, revolutionizing and simplifying the ordering process for customers. Acting as a dynamic interface with the eCON system, it seamlessly integrates into the existing ecosystem, enhancing efficiency and user experience. Rather than replacing, it complements the current framework, ensuring compatibility while introducing a user-centric design. Emphasizing collaborative integration, the configurator is positioned as a pivotal component in the evolution of MAN's vehicle ordering infrastructure, contributing to the broader automotive procurement system.
  

## 2.2 User Characteristics
### 2.2.1 Users
> * **Customers**: End users actively utilizing the Configurator. This user profile includes individuals or corporate representatives aiming to personalize MAN vehicles according to their needs. The Configurator should not only offer a broad range of vehicle options but also transparently display the technical details and costs of the designed vehicle.

> * **Admin**: Employees at dealerships who will use the Configurator to guide customers and manage the order process. Admin must effectively use the Configurator to understand customer preferences and integrate incoming orders into the MAN system. This user profile plays a critical role in enhancing customer satisfaction and improving the order process.

> * **Superadmin**: A person from MAN to supervise,approve or reject additions, updates or deletions to database. They need to be careful for what they are approving and must be knowledgeable about production

## 2.3 General Constraints
> * The Configurator must be compatible with the existing MAN system infrastructure to facilitate seamless data flow and integration of updates.
> * Internet access is a prerequisite for using the Configurator, ensuring customers and admins have access anytime, anywhere.
> * The project budget and timeframe must be maintained within the initially defined limits for successful completion.

## 2.4 Assumptions and Dependencies
### 2.4.1 Assumptions
> * Users are assumed to possess basic computer skills. However, the Configurator aims to have a user-friendly and intuitive interface.
> * Necessary training and guidance resources for using the Configurator will be provided to ensure effective utilization by customers.
> * Customers are expected to regularly update the Configurator, ensuring critical information like accurate pricing and stock status is always current.
### 2.4.2 Dependencies
> * Continuous internet access is fundamental for the Configurator to function smoothly.
> * The Configurator should be linked to the MAN system through regular and timely data integrations.

# 3.REQUIREMENTS SPECIFICATION 
## 3.1 External Interface Requirements
> * **Input Methods:** Keyboard inputs, mouse clicks
> * **Compatibility:** Ensure compatibility across various devices, browsers, and operating systems to reach a wider audience.
> * **Integration with Existing Systems:** The new configurator needs to seamlessly integrate with the existing eCON system, allowing for smooth data transfer and communication between systems.
> * **Data Input and Validation:** Define the data format required from users when configuring their vehicles. Validate inputs to prevent errors and ensure accuracy.

### 3.1.1 User Interface
> * **Intuitive Design:** The interface should be intuitive and easy to navigate, allowing users to find customization options effortlessly.
> * **Visual Clarity:** Clear and appealing visuals should represent vehicle options, colors, features, and configurations. High-quality images or 3D renders can enhance the user experience.
> * **Responsive Design:** Ensure the interface is responsive across various devices (desktop, mobile, tablet) and screen sizes.
> * **Navigation and Layout:** Intuitive menus, categories, or tabs should organize customization options logically. Users should easily move between sections without confusion.
> * **Customization Flow:** Guide users through a step-by-step process to configure their vehicle, displaying available options progressively.
> * **Real-time Updates:** Provide immediate visual feedback when users make changes. Show how modifications affect the vehicle's appearance or specifications instantly.

### 3.1.2 Hardware Interface  
> * **Devices and Platforms**: Desktop Computers, Laptop
> * **Input Devices**: Main input devices are keyboard and mouse. Touchscreen can also be used.
> * **Integration with Hardware Systems**: If the configurator needs to integrate with hardware systems or devices (such as automotive industry-specific machinery or tools), define compatibility and interface protocols.
### 3.1.3 Software Interface  
> * **Integration with eCON System**: Define the protocols, APIs, or interfaces required to seamlessly integrate the configurator with the existing eCON system. This includes data exchange formats, communication methods, and security measures.
> * **Database Connectivity**: Specify how the configurator interacts with the database to retrieve vehicle options, pricing, availability, and user data. Outline data storage, retrieval, and updating procedures.
> * **Compatibility with Web Browsers and Platforms**: Detail the supported web browsers, versions, and operating systems required to access the configurator. Ensure cross-browser compatibility for a consistent user experience.
> * **Backend Infrastructure**: Define the server-side requirements, such as the programming languages, frameworks, databases, and hosting environment needed to support the configurator's functionality.
> * **APIs and Third-Party Services**: Specify any third-party APIs or services (e.g., payment gateways, shipping services) that the configurator needs to integrate with for order processing, payments, or other functionalities.
> * **Data Exchange Formats**: Define the standard data formats (e.g., JSON, XML) for transmitting information between the configurator and other systems or devices, ensuring compatibility and smooth data interchange.
### 3.1.4 Communication Interface 
> * **Client-Server Communication**: Define the communication protocols between the client-side interface (where users interact with the configurator) and the server-side application handling data processing and storage.
> * **APIs and Integration Points**: Specify APIs, endpoints, or interfaces used for communication between the configurator and external systems (e.g., eCON system, inventory databases, payment gateways).
> * **Data Transmission Protocols**: Define the protocols used for data transmission between the user's device and the server (e.g., HTTP/HTTPS protocols for web-based communication).
> * **Real-time Updates**: Outline the mechanisms for real-time updates and notifications to users when changes are made, ensuring a seamless and responsive user experience.


## 3.2 Functional Requirements 
### 3.2.1 Admin Management:
> * **REQ-ADM-1**: An admin account management where admins can log into the system.
> * **REQ-ADM-2**: Admins should be able to add,update or delete  data into the system.   
> * **REQ-ADM-3**: Super admins must have the authority to approve the action taken.
> * **REQ-ADM-4**:Super admin red.
### 3.2.2 Customize Management:
> * **REQ-CM-1**: Users should be able to select gattung options for the region they choose from the eCON system.
> * **REQ-CM-2**: Users should be able to view the features they select on the screen.
### 3.2.3 Delete Custom Option:
> * **REQ-DCO-1**: The system shall provide functionality for the Admin to delete a custom option selected by the user.
### 3.2.4 Add Custom Option:
> * **REQ-ADO-1**: The system shall provide functionality for the Admin to add a new custom option to the system.
### 3.2.5 Role Management:
> * **REQ-RM-1**: The system shall provide functionality for the Superadmin to manage user roles within the system. This includes creating new roles, modifying existing roles, and deleting roles if necessary.
> * **REQ-RM-2**: The Superadmin should be able to assign specific permissions and access levels to each user role, determining the functionalities and features available to users in different roles.


### 3.3.1 Use Case Diagrams
![image](https://github.com/bahadirsanalmis/git_deneme/assets/138588642/0aec839e-2027-413a-bd8f-b4ec314ac9f0)
### 3.3.2 Use Case
#### 3.3.2.1 Select Custom Part
![image](https://github.com/bahadirsanalmis/git_deneme/assets/138588642/468c1333-ba83-4640-a64d-f4e07722affc)
#### 3.3.2.2 Export Choice
![image](https://github.com/bahadirsanalmis/git_deneme/assets/138588642/8991233c-a43f-4e9d-a57f-b708258fac24)
#### 3.3.2.3 View Selection
![image](https://github.com/bahadirsanalmis/git_deneme/assets/138588642/ba6cbad2-4e7d-46ce-b76c-b40dc1805b00)
#### 3.3.2.4 Add New Custom Part
![image](https://github.com/bahadirsanalmis/git_deneme/assets/138588642/06a18894-99fd-43d2-b3a0-27c4404fa940)
#### 3.3.2.5 Update Custom Part
![image](https://github.com/bahadirsanalmis/git_deneme/assets/138588642/96a3e5ce-aeff-424a-b49f-e66ca0409276)
#### 3.3.2.6 Delete Custom Part
![image](https://github.com/bahadirsanalmis/git_deneme/assets/138588642/44f8cd2d-b24f-4edf-8a57-909197143039)
#### 3.3.2.7 Send For Approval 
![image](https://github.com/bahadirsanalmis/git_deneme/assets/138588642/a7a069b1-5e70-467f-a958-4d90f2da2748)
#### 3.3.2.8 Check User Role 
![image](https://github.com/bahadirsanalmis/git_deneme/assets/138588642/d065ea6a-bf77-4cd0-ac8a-a0ce46b38d85)
#### 3.3.2.9 Approve Change to Database
![image](https://github.com/bahadirsanalmis/git_deneme/assets/138588642/f3799efc-e51a-4935-abe9-9ec4ebf91017)

# 4.Non-Functional Requirements
## 4.1 Performance Requirements
> * **REQ-PR-1**: The system must respond to user requests quickly and without delay.
> * **REQ-PR-2**: Configurator must be able to support many users simultaneously.
## 4.2  Security Requirements
> * **REQ-SR-1**: User information must be stored and transmitted securely.
> * **REQ-SR-2**: The system must be protected against unauthorized access
## 4.3 Usability Requirements
> * **REQ-UR-1**: Users must have access to user guides and help documentation to use the system correctly and effectively.
## 4.4 Reliability and Availability Requirements.
> * **REQ-RAR-1**: In case of a possible failure in the system, there must be backup and recovery processes to prevent data loss and ensure quick recovery.
## 4.5 Scalability Requirements 
> * **REQ-SCL-1**: The system must be scalable according to increasing user demands and data volume.
> * **REQ-SCL-2**: The system must be able to maintain its performance in high traffic situations.
## 4.6 Compatibility Requirements 
> * **REQ-COMP-1**:The configurator must be seamlessly integrated with Man's existing systems, especially the eCON system.
> * **REQ-COMP-2**:The web browsers that the configurator should be compatible with (such as Chrome, Firefox, Safari, Edge) and their versions should be specified.
## 4.7 Maintainability Requirements
> * **REQ-MAINT-1**: The system must be easily maintainable for adding new features or performing updates.
> * **REQ-MAINT-2**: There should be an effective maintenance process in the system to eliminate possible errors and distribute updates.
## 4.8 Extensibility Requirements 
> * **REQ-EXT-1**: The system should be easily extensible to adapt to future needs.
> * **REQ-EXT-2**: Configurator must have a modular structure to add new configuration options or features.

