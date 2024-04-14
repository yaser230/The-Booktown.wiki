# Software Requirement Specifications
 ## 1. Overview
Title: Utilizing Mobile Phones for Rural Health Data Collection: Transitioning to Web-Based Platform

In today's era, mobile phones have become ubiquitous, primarily utilized for voice communications. However, they are also evolving into essential tools for data collection within Information and Communication Technology (ICT) systems. The Rural Health Data Collection Project (RHDCP) aims to leverage mobile phones for gathering rural health data, which is then uploaded to a centralized server.

The ICT system employed for data collection through mobile handheld devices utilizes General Packet Radio Service (GPRS) and Short Messaging Services (SMS). Accessing the mobile application for data collection is facilitated through GPRS and SMS. The application is meticulously designed with an intuitive and user-friendly graphical interface. It incorporates redundancy schemes, such as seamlessly switching to SMS in the absence of GPRS, offline data storage capability in case of network issues, and alerts users in case of inadequate memory, offering alternative actions.

Functional requirements have led to challenging design constraints, primarily stemming from limitations inherent in developing applications for mobile devices. While employing high-standard mobile devices (priced above USD 200) could potentially mitigate these limitations, the major drawback is the increased cost associated with such devices.

To overcome these challenges and transition towards a more accessible and cost-effective solution, the RHDCP is considering migrating its data collection platform to a web-based system. This transition would enable users to access the data collection application through web browsers on their mobile devices or computers, eliminating the need for specialized, high-cost mobile devices.

By transitioning to a web-based platform, the RHDCP aims to maintain the efficiency and effectiveness of data collection while simultaneously reducing costs and increasing accessibility. This shift would empower users in rural areas to participate in data collection efforts using their existing mobile devices or readily available computers, thereby enhancing the project's reach and impact.

## 2. Functionality
#### The application has two parts:
1. Web application must be contains online book store.
2. The web application allow users to shopping and bye its selected books.

## 2.1 Functional Requirement:

Healthcare workers are required to bring along their mobile phones equipped with the health application during their visits to villages for health assessments. They are tasked with completing the health survey forms using the web-based platform accessible through their mobile devices. Upon completing the survey, the data is securely transmitted to the RTBP server via the web interface, ensuring seamless integration and real-time data collection. This transition to a web-based system streamlines the process, allowing healthcare workers to efficiently gather and submit health data while in the field, ultimately contributing to the improvement of rural healthcare services.

#### The Web application has following functions:
1. Registration.
2. Register locations.
3. Allow users to sell and bye the books.
4. Delivery service. 
5. Dividing books into categories.

#### 2.1.1 Real Need:
1. Create profile
   * Allow user to create his own profile with his specific information.
   * Store user data i safe ang give it a privacy.

## 2.2 Use case diagram:

![Untitled Diagram](https://github.com/yaser230/The-Booktown/assets/163129156/1e85d201-b993-404f-a786-5e54c6352f9f)

 