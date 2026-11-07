**DEVELOPMENT AND IMPLEMENTATION OF A SUPPLY CHAIN AND INVENTORY MANAGEMENT FOR AGENCIES WITH SMART WAREHOUSING** 

**SYSTEM AND QR SCANNER** 

A Capstone 

Presented to the Faculty of 

The College of Computing Studies Bestlink College of the Philippines 

In Partial Fulfilment 

of the Requirements for the Degree Bachelor of Science in Information Technology 

**SHAN CAI O. CONAG JOELLA J. GERNALE GERRY MAE JOY T. RAMOSO ZARAH JANE G. SOTTO FRANIE JOY A. VALIENTE** 

September 2026 

ii 

# **APPROVAL SHEET** 

This capstone entitled **DEVELOPMENT AND IMPLEMENTATION OF A SUPPLY CHAIN AND INVENTORY MANAGEMENT FOR AGENCIES WITH SMART WAREHOUSING SYSTEM AND QR SCANNER,** prepared and submitted by **Shan Cai O. Conag, Joella J. Gernale, Gerry Mae Joy T. Ramoso, Zarah Jane G. Sotto, and Franie Joy A. Valiente,** in partial fulfilment of the requirements for the degree of Bachelor of Science in Information Technology, has been examined and is recommended for acceptance and approval Oral Defense. 

### **RONALD G. ROLDAN JR.** 

Adviser 

### **CAPSTONE REVIEW PANEL** 

Approved by the Committee on Oral Examination with a grade of 

**<mark>REYNANTE B. PONAY, CpE VINCENT CARLO T. GARADOS</mark>** Member                                                     Member 

### **<mark>ROMMEL J. CONSTANTINO, DIT</mark>** 

Chairperson 

Accepted and approved in partial fulfillment of the requirements for the degree of Bachelor of Science in Information Technology. 

### **ROMMEL J. CONSTANTINO, DIT** 

Dean, College of Computing Studies 

Date of Pre-Oral Defense: 

iii 

# **ACKNOWLEDGEMENT** 

The researchers would like to extend their heartfelt gratitude and sincere appreciation to the following individuals who, in one way or another, contributed to the completion of this study: 

**Dr. Maria M. Vicente,** President/CEO, Bestlink College of the Philippines, for her visionary leadership, unwavering support and commitment to academic excellence that continuously inspire the research community of the institution; 

**Dr. Edith M. Vicente** , Senior Executive Vice President, for her invaluable guidance, encouragement, and dedication to fostering a culture of research and innovation within the college; 

**Dr. Glenn S. Cabacang** , Executive Vice President, for his steadfast support, administrative assistance, and motivation extended to the researchers throughout the conduct of this study; 

**Dr. Ryan A. Ignacio** , Vice President for Academic Affairs, for his intellectual guidance, constructive advice, and continuous encouragement in the pursuit of academic and research endeavors; 

**Engr. Diosdado T. Leno** , Vice President for Academic Support and Admin Services, for his logistical support, administrative assistance, and facilitation of the resources necessary for the completion of this research; 

iv 

**Dr. Joy Evelyn A. Ignacio,** Director, Center for Research, Extension, Internationalization, Network and Linkages, for her expert guidance, technical support, and tireless efforts in promoting research excellence among students and faculty; 

**Dr. Rommel J. Constantino** , Dean, College of Computing Studies, for his wholehearted support, professional advice, and encouragement that greatly motivated the researchers to complete this manuscript; 

**Dr. Rommel J. Constantino** , Program Head, Bachelor of Science in Information Technology, for his administrative support, constructive suggestions, and continuous motivation throughout the research process; 

**Mr. Ronald G. Roldan Jr.** , Research Adviser, for his patience, expertise, time, and invaluable guidance in shaping this study from its inception to its successful completion; 

Panel, **<mark>Mr./Ms.</mark>** <mark>,</mark> **<mark>Mr/Ms.</mark>** <mark>, and</mark> **<mark>Mr./Ms.</mark>** <mark>,</mark> for their critical insights, constructive criticisms, and expert recommendations that greatly improved the quality and integrity of this research; 

**Respondents** , who generously gave their time, honest answers, and cooperation, without whom the data gathering phase of this study would not have been possible; 

**Families and Friends** , for their unconditional love, moral support, understanding, and endless encouragement throughout the challenges and triumphs encountered in the completion of this research; and 

v 

Above all, to the **Almighty God** , for the wisdom, strength, good 

health, and guidance bestowed upon the researchers, and for making all things possible through His grace and providence. 

**THE RESEARCHERS** 

vi 

# **DEDICATION** 

This business research study is wholeheartedly dedicated first and foremost to the researchers, for executing dedication, time, effort, motivation, sacrifice, and courage to make this conducting study a fruitful and successful piece of work. 

To our beloved parents who have been our inspiration and gave us strength when we thought of giving up, which continually provides their moral, spiritual, emotional, and financial support. 

To each sibling and circle of friends who shared their words of advice and encouragement to finish this study. 

To the research advisers and professors, for extending help by giving guidance, supervision, time and wisdom to the researchers in conducting this business research study. 

And lastly, above all, to our Almighty God, for giving guidance, strength, power of mind, protection, skills and for giving us a healthy life. All of these we offer to you. 

**THE RESEARCHERS** 

vii 

# **ABSTRACT** 

Title: **DEVELOPMENT AND IMPLEMENTATION OF A SUPPLY CHAIN AND INVENTORY MANAGEMENT FOR AGENCIES WITH SMART WAREHOUSING SYSTEM AND QR SCANNER** 

Authors: **SHAN CAI O. CONAG** 

**JOELLA J. GERNALE** 

**GERRY MAE JOY T. RAMOSO** 

**ZARAH JANE G. SOTTO** 

**FRANIE JOY A. VALIENTE** 

Degree: **Bachelor of Science of Information Technology** 

Major: **Information Management, Information Security, Network** 

### **Administrative** 

Date of Completion: 

Manual inventory management practices remain prevalent in many organizations despite being associated with recording errors, stock discrepancies, and operational inefficiencies. Conventional approaches relying on spreadsheet-based recording and manual stock checking have proven insufficient for agencies that require accurate, real-time visibility into their inventory, procurement, and warehouse operations. 

viii 

This study presents the development and implementation of a Supply Chain and Inventory Management System for agencies, integrated with a Smart Warehousing System and QR Code Scanner as part of the Integrated Service Management and Enterprise Resource System (ISMERS). The proposed system consolidates six functional submodules — Smart Warehousing System, Inventory Management System, Procurement and Sourcing Management, Supplier/Vendor Management, Purchase Order Management, and Document Tracking and Logistics Records System — into a single interconnected platform. 

The system was developed using an adapted Agile Scrum framework, supported by a microservices architecture, REST API-based integration, session-based authentication with MFA and OTP, and a CI/CD pipeline managed through GitHub Actions. Development was guided by ISO/IEC 25010, the NIST Cybersecurity Framework 2.0, and the Data Privacy Act of 2012. 

The proposed system is expected to reduce manual recording errors through QR code-based inventory transactions, improve warehouse operations through real-time stock monitoring, streamline procurement and supplier management, and support informed decision-making through live dashboards and analytical reports. Integration with other ISMERS modules through a centralized API Gateway aims to eliminate data silos and support coordinated supply chain operations across the agency. 

ix 

# **TABLE OF CONTENTS** 

|||**Page**|
|---|---|---|
|**TITLE PAGE**||**i**|
|**APPROVAL SHEE**|**T**|**ii**|
|**ACKNOWLEDGM**|**ENT**|**iii**|
|**DEDICATION**||**vi**|
|**ABSTRACT**||**vii**|
|**TABLE OF CONT**|**ENTS**|**ix**|
|**LIST OF TABLES**||**xv**|
|**LIST OF FIGURES**||**xvi**|
|**LIST OF APPEND**|**ICES**|**xvii**|
|**CHAPTER**|||
|**1**<br>**INTR**|**ODUCTION**||
|1.1.|Project Background and Motivation|**1**|
|1.2.|Problem Statement <br>  <br>|**5**|
|1.3.|Project Vision and Scope  <br>|**7**|
|1.4.|Objectives and Goals<br>  <br>|**9**|
|1.5.|Significance and Relevance  <br>|**10**|
|1.6.|Definition of Terms <br>  <br>|**12**|
|1.7.|Structure of the Document  <br>|**14**|



x 

### **CHAPTER** 

|**2**<br>**RELATED LITERATURE, STUDIES, AND TECHNIC**<br>**BACKGROUND**|**AL**|
|---|---|
|**2.1 Review of Related Literature**|**16**|
|**2.2 Analysis of Related Studies**||
|**and Existing Systems**|**21**|
|**2.3 Agile Scrum Methodology**|**24**|
|**2.4 Emerging Technologies, Intelligent**||
|**Systems, and Standards in Modern**||
|**Information Systems**|**26**|
|2.4.1 Microservices Architecture|**27**|
|2.4.2 Data Analytics and Business||
|Intelligence|**28**|
|2.4.3 Cybersecurity|**29**|
|2.4.4 Data Privacy|**30**|
|2.4.5 Software Quality Standards|**31**|
|2.4.6 Cloud Computing|**32**|
|**2.5 DevOps Culture and CI/CD Practices**|**33**|
|**2.6 Enterprise Architecture & System Integration**|**34**|
|**2.7 Conceptual Framework**|**35**|
|**2.8 Theoretical Paradigm**|**36**|



xi 

### **CHAPTER** 

**3         METHODOLOGY AND PROJECT MANAGEMENT 3.1 The Adapted Agile Scrum Framework 38** 3.1.1 Team Roles and Responsibilities 3.1.2 Scrum Events 3.1.3 Scrum Artifacts 3.1.4 Toolstack **3.2 Architectural Design Decisions 62** 3.2.1 Why Microservices? Justify the choice over Monolithic architecture. 3.2.2 Core Architectural Patterns Used **3.3 Development, Operations, and Quality Assurance (QA) Methodology 64** 3.3.1 DevOps Toolchain 3.3.2 CI/CD Pipeline Design 3.3.3 Testing Strategy **3.4 Innovation Framework 72 CHAPTER 4 SYSTEM DESIGN, DEVELOPMENT, AND IMPLEMENTATION 4.1 Requirements Engineering 74** 4.1.1 Stakeholder Analysis 

xii 

|4.1.2 Elicitation Techniques||
|---|---|
|4.1.3 Functional Requirements||
|4.1.4 Non-Functional Requirements||
|4.1.5 User Stories, Acceptance Criteria, and||
|Use Cases||
|**4.2 High-Level System Design**|**75**|
|4.2.1 System Context Diagram||
|4.2.2 Overview of the Integrated System||
|**4.3 Business Process Architecture (BPMN 2.0)**|**76**|
|4.3.1 As-Is Process Model||
|4.3.2 To-Be Process Model||
|4.3.3 Analysis of Improvements||
|**4.4 Application Architecture**|**80**|
|4.4.1 Component Diagram||
|4.4.2 Detailed UML Diagrams for Key||
|Services||
|**4.5 Data Architecture and Design**|**86**|
|4.5.1 Logical Data Model||
|4.5.2 Physical Data Model||
|4.5.3 Data Dictionary||
|4.5.4 Data Flow Diagrams (Level 0, Level 1)||
|**4.6 Technology Architecture & Infrastructure**|**92**|



|4.6.1 Technology Stack Justification<br>4.6.2 Deployment Architecture||xiii|
|---|---|---|
|4.6.3 Network and Security Design<br>4.6.4 Cloud Infrastructure|||
|**4.7 Development Journey**|**95**||
|4.7.1 Sprint Summaries|||
|4.7.2 Key Technical Challenges and Solutions|||
|**4.8 Implementation Strategy**<br>4.8.1 Deployment Plan|**98**||
|4.8.2 Migration Plan|||
|4.8.3 User Training and Change Management|||
|**4.9 Testing and Quality Assurance Report**|**100**||
|4.9.1 Test Plan|||
|4.9.2 Summary of Test Results|||
|4.9.3 Performance Test Report|||
|4.9.4 Security Audit Findings|||
|**4.10 Results and Evaluation**|**104**||
|**4.10.1 User Acceptance Testing (UAT) Protocol**|||
|**and Results**<br>|**106**||
|**4.10.2 Validation Against Objectives**|**108**||
|**4.10.3 Project Retrospective**|**110**||



xiv 

|**CHAPTER**||
|---|---|
|**5          CONCLUSION**||
|**5.1 Summary of the Project**|**112**|
|**5.2 Conclusion**|**114**|
|**5.3 Project Contributions**|116|
|**5.4 Recommendations**|**118**|
|5.4.1 For Future Enhancement||
|5.4.2 For Implementation||
|5.4.3 For Future Researchers||
|**REFERENCES**|**75**|
|**APPENDICES**|**80**|
|**CURRICULUM VITAE**|**82**|



xv 

# **LIST OF TABLES** 

|**Table**||**Page**|
|---|---|---|
|1|Roles and Responsibilities|40|
|2|Sprint Cycle|42|
|3|Product Backlog (User Stories)|45|
|4|Product Backlog for Analytics|54|
|5|Product Backlog for EIS Information Security|54|
|6|Product Backlog for EIS Standards|55|
|7|Product Backlog for EIS Integration|55|
|8|Product Backlog for EIS Analytics|55|
|9|Sprint Backlog (User Stories)|55|
|10|Scrum Board|57|
|11|Toolstack|62|
|12|DevOps Toolchain|67|



xvi 

# **LIST OF FIGURES** 

|**Figur**|**e**|**Page**|
|---|---|---|
|1|Conceptual Framework|35|
|2|Theoretical Paradigm|36|
|3|Agile Scrum Framework|39|
|4|Burndown Chart|61|
|5|Microservices Diagram|63|
|6|API Gateway|66|
|7|Infrastructure as a Code (IaC)|68|
|8|CI/CD Pipeline|69|
|9|Communication Pattern|80|
|10|Data Flow Diagram|81|
|11|Monitoring and Alerting|86|
|12|Integration Diagram|88|
|13|Data Flow Diagram<br>|89|
|14|Use Case Diagram|92|
|15|Sequence Diagram|93|
|16|Flowchart|93|



xvii 

# **LIST OF APPENDICES** 

### **Appendix A: DETAILED TECHNICAL DOCUMENTATION** 

A.1 System Architecture 

A.2 Information Systems Integration 

A.3 Application Design and Development 

A.4 Database Schema and Data Management 

A.5 Network Configuration 

A.6 Deployment and Infrastructure 

A.7 Security Measures 

A.8 Testing and Quality Assurance 

A.9 System Monitoring and Maintenance 

A.10 APIs and Integration Points 

A.11 User Documentation 

A.12 Known Issues and Troubleshooting 

A.13 Version Control and Source Code Repository 

A.14 DevOps and CI/CD 

A.15 Licensing and Open Source Libraries 

A.16 Performance Metrics and Monitoring 

### **Appendix B: Project Management Artifacts** 

**B.1** Project Charter / Proposal 

**B.2** Sprint Backlogs and Burndown Charts 

**B.3** Meeting Minutes (Key decisions should be documented) 

xviii 

**B.4** Gantt Chart or Project Timeline 

### **Appendix C: Research and Requirements Artefacts** 

**C.1** Approved Adviser Acceptance Form 

**C.2** Company Endorsement / Memorandum of Agreement 

**C.3** Survey Questionnaires and Raw Data 

**C.4** Interview Transcripts and Guides (Anonymized) 

**C.5** UAT Forms and Signed Off Sheets 

**C.6** Certificate of Originality 

**Appendix D: Certificate of Technical Adviser and Grammarian** 

**Appendix F: Defense and Validation** 

**F.1** Panel Evaluation Sheets (Signed) 

**F.2** Photos from Defense and Pilot Testing 

**F.3** Certificates of Copyright / Patent Application (If any) 

**Appendix G: Access Links (All valid for 3 years)** 

**G.1 Live System URL** 

**G.2** Source Code Repository (e.g., GitHub) 

**G.3** Comprehensive Online Documentation (e.g., ReadTheDocs, GitBook) 

**G.4** System Demo Video (YouTube/Vimeo) 

**G.5** CI/CD Pipeline Dashboard (if publicly accessible) 

**Appendix H:** Technical Adviser Curriculum Vitae 

**Appendix I** : Research Adviser Curriculum Vitae 

**Appendix J** : Researcher’s Curriculum Vitae 

1 

# **CHAPTER 1 INTRODUCTION** 

## **1.1 Project Background and Motivation** 

Supply chain management (SCM) has become an essential component of modern organizational operations by enabling organizations to improve efficiency, strengthen capabilities, and support long-term business performance. Lee (2021) found that implementing SCM strategies strengthens organizational competencies and improves operational performance. The study further concluded that adopting structured SCM strategies directly enhances business performance by developing organizational capabilities in areas such as production, technology commercialization, research and development, and marketing. Consequently, integrating effective SCM strategies with strong organizational competencies promotes sustainable organizational performance, highlighting the importance of supply chain management in today's business environment. 

Many organizations continue to rely on conventional inventory management practices that involve manual recording, inventory checking, and order processing as part of their daily warehouse operations. Kubáňová et al. (2022) observed that existing warehouse processes often depend on multiple manual activities, including recording inventory information and checking stock balances, which remain integral to inventory and ordering 

2 

procedures. The authors also noted that manually transferring inventory data into spreadsheet applications, such as Microsoft Excel, is a common practice in warehouse operations, increasing reliance on manual record management. Similarly, Yaqin et al. (2024) reported that manual recording and reporting methods continue to be used in inventory management despite being susceptible to operational inefficiencies, indicating that many organizations have yet to fully transition to digital inventory management systems. 

Although manual inventory management remains common in many organizations, it is often associated with operational challenges that affect the accuracy and reliability of inventory records. Kubáňová et al. (2022) identified common inventory management errors arising from manual recording, including incorrect stock balances, manual data entry mistakes, ordering errors, and discrepancies between physical inventory and system records. The study also found that repeatedly rewriting inventory information into spreadsheet applications increases the likelihood of recording errors and contributes to inconsistencies between actual warehouse inventory and recorded stock information. Similarly, Vaičiūtė and Katinienė (2025) reported that warehouse processes performed without automation are more susceptible to operational errors and that inventory data verification is among the warehouse processes most in need of improvement. In 

3 

addition, Yaqin et al. (2024) found that poor inventory recording can result in missing inventory records, stock shortages, and overstocking, highlighting the operational limitations of conventional inventory management practices. 

The challenges associated with conventional inventory management practices highlight the need for organizations to adopt more advanced and technology-driven approaches. Vaičiūtė and Katinienė (2025) concluded that enhancing logistics information systems helps reduce human error, accelerate operational processes, and improve information sharing, while emphasizing that warehouse automation should be implemented alongside information systems to achieve greater operational improvements. Likewise, Tao et al. (2024) demonstrated that real-time inventory optimization and demand-based inventory adjustments enable more efficient replenishment and support sustainable inventory management. Similarly, Yaqin et al. (2024) concluded that integrating modern technologies into inventory management improves operational efficiency and accuracy. Collectively, these findings indicate that QR Code technology, real-time inventory monitoring, warehouse automation, and integrated information systems represent key technological advancements that can address the limitations of conventional inventory management practices. 

4 

To address the limitations of conventional inventory management, organizations are increasingly adopting integrated inventory systems supported by warehouse automation, real-time monitoring, and QR Code technology. Vaičiūtė and Katinienė (2025) concluded that warehouse automation and integrated information systems enhance operational safety, improve warehouse processes, and effectively support warehouse functions. Likewise, Tao et al. (2024) demonstrated that intelligent inventory management models improve cost efficiency, maintain service quality, and optimize inventory replenishment by adapting to changing operational demands. Furthermore, Yaqin et al. (2024) found that QR Code-based inventory systems enhance efficiency, accuracy, transparency, and decision-making through real-time data, while reducing inventory discrepancies, minimizing human error, improving accountability, and supporting scalable inventory management across multiple organizational units. Guided by these technological advancements, the proposed study aims to develop a Supply Chain and Inventory Management System integrated with a Smart Warehousing System and QR Code Scanner to improve inventory monitoring, warehouse operations, and information management within agencies. 

Considering the increasing importance of effective supply chain and inventory management, the persistence of manual inventory practices, the 

5 

operational issues they create, and the growing adoption of modern inventory technologies, there is a need to develop solutions that improve inventory management within agencies. Motivated by these challenges and opportunities, this study proposes the development and implementation of a Supply Chain and Inventory Management System integrated with a Smart Warehousing System and QR Code Scanner. The proposed system is intended to provide a centralized platform for inventory monitoring, warehouse management, and supply chain operations by supporting real-time inventory tracking, improving record accuracy, streamlining warehouse processes, and facilitating informed decision-making. Ultimately, the study aims to contribute to the digital transformation of agency inventory management by providing a more efficient, reliable, and technology-driven solution for managing organizational resources. 

## **1.2 Problem Statement** 

### **General Problem** 

How can the development of a Supply Chain and Inventory Management System with a Smart Warehousing System and QR code technology improve inventory management, warehouse operations, procurement 

6 

processes, supplier management, and logistics document tracking for agencies? 

### **Specific Research Questions** 

The study seeks to answer the following questions: 

1. How can QR code technology reduce manual inventory recording 

errors and improve inventory accuracy? 

2. How can the proposed system efficiently manage inventory resources through centralized inventory monitoring and real-time stock updates? 

3. How can the Smart Warehousing System improve the receiving, storage, retrieval, and monitoring of inventory items? 

4. How can Inventory Management, Procurement & Sourcing Management, and Purchase Order Management submodules improve inventory replenishment and help prevent stock shortages and overstocking? 

5. How can the Document Tracking and Logistics Records System (DTRS) improve document monitoring, logistics tracking, and procurement traceability? 

7 

6. How can the integration of the Supply Chain and Inventory Man- 

agement module with other ISMERS modules improve information sharing and reduce data duplication across agency operations? 

## **1.3 Project Vision and Scope** 

### **Project Vision** 

The project aims to develop a Supply Chain and Inventory Management System for agencies that improve the management of inventory, procurement, warehouse operations, suppliers, and logistics records through a centralized information system. By integrating a Smart Warehousing System with QR code technology, the system aims to make inventory transactions more accurate, reduce manual recording, and provide real-time monitoring of inventory and warehouse activities. 

The project also supports the integration of the Supply Chain and Inventory Management module with other modules of the Integrated Service Management and Enterprise Resource System (ISMERS) to improve coordination and information sharing between related business processes. 

### **In-Scope** 

8 

The project covers the design and development of the following sub- 

modules under the Supply Chain and Inventory Management module: 

- Smart Warehousing System (SWS) 

- Inventory Management System (IMS) 

- Procurement & Sourcing Management (PSM) 

- Supplier/Vendor Management (SVM) 

- Purchase Order Management (POM) 

- Document Tracking & Logistics Records System (DTRS) 

The system focuses on managing inventory, warehouse operations, procurement activities, supplier information, purchase order processing, and logistics document tracking using QR code technology. It also supports inventory monitoring, document traceability, and information sharing with other ISMERS modules to improve daily operations and decision-making. 

### **Out-of-Scope** 

The following are outside the boundaries of the proposed system: 

9 

- Payment Processing. The system records and monitors purchase orders and procurement transactions but does not process actual financial payments. Payment processing is handled by the Financial Management System module of ISMERS. 

- Employee and HR Management. The system tracks asset issuance to agency personnel but does not manage employee records, payroll, or HR-related functions. These are handled by the Human Resource Information and Operations module of ISMERS. 

- Fleet Scheduling and Dispatch. The system monitors delivery statuses and logistics documents through DTRS but does not manage actual fleet scheduling, vehicle dispatch, or driver assignments. These functions belong to the Fleet and Transportation Management module of ISMERS. 

- Physical Warehouse Infrastructure. The system manages warehouse data, inventory records, and QR-based transactions but does not cover the physical setup, layout planning, or maintenance of warehouse facilities. 

10 

- Other ISMERS Modules. The development of all other ISMERS modules is outside the scope of this project. However, the proposed system is designed to exchange information with other integrated modules as part of the overall enterprise architecture. 

## **1.4 Objectives and Goals** 

### **General Objective** 

To design and develop a Supply Chain and Inventory Management System for agencies with a Smart Warehousing System and QR code technology to make inventory management, procurement, warehouse operations, supplier management, and document tracking more organized and efficient. 

### **Specific Objectives** 

The project specifically aims to: 

1. Develop a QR code-based inventory tracking system to reduce 

manual recording errors and improve inventory accuracy. 

2. Develop a Smart Warehousing System to make receiving, storing, 

retrieving, and monitoring inventory faster and more organized. 

11 

3. Develop an Inventory Management System that provides real- 

time stock monitoring and inventory updates. 

4. Develop Procurement & Sourcing Management and Purchase Or- 

der Management modules to make the procurement process more efficient. 

5. Develop a Supplier/Vendor Management module for managing supplier information, accreditation, and performance records. 

6. Develop a Document Tracking and Logistics Records System (DTRS) for tracking procurement documents and logistics activities. 

7. Integrate the Supply Chain & Inventory Management module with 

other ISMERS modules for better information sharing. 

## **1.5 Significance and Relevance** 

This study is expected to contribute to improving supply chain and inventory management practices within agencies through the development of a Supply Chain and Inventory Management System integrated with a Smart Warehousing System and QR Code Scanner. By addressing the limitations of manual inventory management, the proposed system aims to 

12 

improve inventory accuracy, warehouse operations, procurement processes, and decision-making. 

### **Practical Significance** 

**Agencies.** The proposed system is expected to provide a centralized platform for managing inventory, procurement, supplier information, warehouse operations, and document tracking. It may improve operational efficiency, enhance inventory visibility, and support more effective resource management. 

**Warehouse and Inventory Personnel.** The system may simplify inventory recording, stock monitoring, and warehouse transactions through QR Code technology and real-time inventory updates, reducing manual errors, and improving operational efficiency. 

**Procurement Personnel.** The proposed system may support procurement activities by providing accurate inventory information for purchase planning, supplier coordination, and replenishment management. 

**Management and Decision Makers.** The system may provide centralized and real-time inventory information that supports better planning, resource allocation, and informed decision-making. 

13 

**Employees.** Employees may benefit from improved inventory availability and faster access to organizational resources through more efficient inventory and warehouse operations. 

### **Theoretical Significance** 

**Future Researchers.** This study may serve as a reference for future researchers conducting studies related to supply chain management, inventory management, smart warehousing, QR Code technology, and integrated information systems. 

**IT Students and Developers.** The proposed system demonstrates how microservices architecture, QR code technology, and Agile Scrum methodology can be applied in developing an enterprise-level supply chain and inventory management system. It may serve as a practical reference for students and developers working on similar integrated information systems within an enterprise resource planning context. 

## **1.6 Definition of Terms** 

**Document Tracking and Logistics Records System (DTRS).** In this study, it refers to the component responsible for recording, monitoring, and tracking logistics-related documents and inventory transactions throughout the procurement and warehouse processes. 

14 

### **Integrated Service Management and Enterprise Resource Sys-** 

**tem (ISMERS).** In this study, it refers to the integrated enterprise system composed of multiple functional modules that support various organizational operations, with the proposed Supply Chain and Inventory Management System serving as one of its interconnected modules. 

**Inventory Management.** In this study, it refers to the process of recording, monitoring, organizing, and controlling inventory levels, stock movements, and replenishment activities to ensure the availability and proper utilization of organizational resources. 

**Procurement.** In this study, it refers to the process of planning, requesting, purchasing, and acquiring goods or materials needed to support agency operations through the proposed system. 

**Purchase Order Management.** In this study, it refers to the process of creating, approving, monitoring, and managing purchase orders to ensure that procurement activities are properly documented and tracked. 

**QR Code.** In this study, it refers to a two-dimensional matrix barcode used to encode inventory item information, enabling fast identification and data retrieval through a QR code scanner integrated into the proposed system. 

15 

**QR Code Scanner.** In this study, it refers to the scanning technology integrated into the proposed system for identifying inventory items, recording warehouse transactions, and updating inventory information accurately and efficiently. 

**Real-Time Inventory Monitoring.** In this study, it refers to the continuous updating of stock records as inventory transactions occur, ensuring that inventory data accurately reflects current stock levels at any given time. 

**Smart Warehousing System.** In this study, it refers to the warehouse management component of the proposed system that utilizes QR Code technology to improve the physical processes of receiving, storing, retrieving, and tracking inventory items within the warehouse. 

**Supplier Management.** In this study, it refers to the process of maintaining supplier information, monitoring supplier performance, and managing supplier-related transactions to support procurement activities. 

**Supply Chain Management (SCM).** In this study, it refers to the integrated management of inventory, procurement, supplier information, purchase orders, and logistics records within the proposed Supply Chain and Inventory Management System to support efficient agency operations. 

16 

## **1.7 Structure of the Document** 

This manuscript is organized into five chapters that present the development and implementation of the proposed Supply Chain and Inventory Management System integrated with a Smart Warehousing System and QR Code Scanner. 

**Chapter 1: Introduction** presents the project background and motivation, problem statement, project vision and scope, objectives and goals, significance and relevance of the study, definition of terms, and the overall structure of the manuscript. 

**Chapter 2: Review of Related Literature, Related Studies, and Technical Background** discusses the literature and studies related to supply chain management, inventory management, smart warehousing, QR Code technology, enterprise systems, and other technologies relevant to the proposed system. It also presents the conceptual framework and theoretical paradigm that support the study. 

**Chapter 3: Methodology and Project Management** describes the research methodology, Agile Scrum framework, project management approach, architectural design decisions, DevOps practices, and innovation framework adopted in developing the proposed system. 

17 

### **Chapter 4: System Design and Development** presents the system 

requirements, business process architecture, system design, application architecture, data architecture, database design, implementation, testing, and evaluation of the proposed system. 

### **Chapter 5: Summary, Conclusions, and Recommendations** 

summarize the findings of the study, presents the conclusions drawn from the project, and provides recommendations for future improvements and related research. 

18 

# **CHAPTER 2** 

## **RELATED LITERATURE, STUDIES, AND TECHNICAL BACKGROUND** 

## **2.1 Review of Related Literature** 

## **Foreign Literature** 

Supply chain management (SCM) has become an essential organizational strategy for improving operational efficiency and coordinating business processes. Lee (2021) found that SCM strategies and organizational competencies significantly influence overall business performance and that organizations implementing SCM strategies demonstrate stronger organizational competencies and operational performance than those without such strategies. The study further concluded that established SCM strategies, including Vendor-Managed Inventory (VMI), Enterprise Resource Planning (ERP), Collaborative Planning, Forecasting and Replenishment (CPFR), Warehouse Management Systems (WMS), and outsourcing, contribute to improved operational and financial performance. Moreover, Lee (2021) emphasized that organizations achieve better outcomes when SCM strategies are effectively integrated with organizational competencies. These findings highlight the importance of implementing an integrated supply chain information system that supports coordinated inventory, warehouse, procurement, and supplier management processes. 

19 

Effective inventory management is likewise recognized as a critical component of supply chain operations. Kubáňová et al. (2022) observed that manual inventory recording, stock checking, and order creation resulted in workflow inefficiencies, while repeated manual data entry increased the risk of inventory errors and inconsistencies between physical stock and system records. Similarly, Yaqin et al. (2024) reported that unrecorded inventory data may lead to stock shortages, excess inventory, and poor inventory visibility. Meanwhile, Tao et al. (2024) demonstrated that dynamically adjusting inventory thresholds according to forecasted demand improves replenishment planning and supports more efficient inventory decisions. Collectively, these studies indicate that accurate inventory records, reduced manual processing, and data-driven replenishment planning are essential for maintaining inventory accuracy and supporting efficient supply chain operations. 

Recent studies have also emphasized the value of smart warehousing and QR-based technologies in improving warehouse management. Vaičiūtė and Katinienė (2025) reported that enhancing warehouse information systems reduces human error, accelerates warehouse processes, and improves information sharing, while warehouse automation strengthens operational safety and service quality. The study further identified data 

20 

verification and storage-location management as key warehouse processes requiring improvement. Supporting these findings, Kubáňová et al. (2022) concluded that barcode technology reduces processing errors, minimizes manual data entry, and simplifies logistics activities, making it a practical solution for warehouse operations. Likewise, Yaqin et al. (2024) demonstrated that automatically generated QR codes enable unique item identification, real-time tracking, and comprehensive audit trails while reducing human error. Together, these studies support the adoption of smart warehousing technologies and QR-based data capture to improve inventory visibility, warehouse efficiency, transaction accuracy, and operational traceability. 

## **Local Literature** 

Local studies emphasize the importance of integrating inventory and procurement processes to improve operational efficiency and ensure the continuous availability of organizational resources. Bautista and Young (2022) explained that inventory shortages can disrupt business operations, highlighting the need to maintain sufficient stock levels while preventing unnecessary overstocking. Their study further demonstrated that structured replenishment planning, reorder points, and standardized inventory procedures help organizations maintain appropriate inventory levels and improve replenishment decisions. Likewise, Pabustan (2025) found that 

21 

manual procurement and inventory systems contribute to overstocking, expired inventory, and inefficient budget utilization. To address these issues, the developed Online Procurement and Inventory System integrated procurement, inventory management, and demand forecasting, resulting in improved procurement efficiency, reduced stock wastage, and better inventory planning. Similarly, Anade et al. (2023) reported that conventional manual inventory methods are no longer sufficient because fragmented processes and limited system integration lead to inventory inaccuracies, operational delays, stock shortages, overstocking, and increased operating costs. 

Local literature also highlights the benefits of integrating procurement, supplier management, and document-tracking processes within a centralized information system. Pabustan and Concepcion (2026) developed an integrated procurement platform that digitized the end-to-end procurement process through automated procurement planning, real-time document monitoring, supplier evaluation, and centralized transaction records. Their findings showed that automation and centralized workflows improved data integrity, reduced procurement lead times, simplified document routing, and strengthened transaction transparency. The study also demonstrated that integrating inspection, acceptance, document monitoring, supplier quotation management, and inventory accountability supports 

22 

more organized procurement operations and improves the overall management of institutional resources. 

Another recurring theme in local literature is the use of QR technology and automated inventory systems to improve inventory visibility and warehouse operations. Llabres (2023) developed a QR code-based inventory management system capable of maintaining supplier records, monitoring real-time inventory conditions, generating reports, and retrieving product information through QR scanning. The study identified inconsistent tracking, manual documentation, inventory loss, inaccurate inventory records, and inefficient inventory processes as common operational problems that could be addressed through computerized inventory management. The system also supported goods receiving, inventory transfers, stock adjustments, inventory counting, and centralized product records. The author concluded that QR-based inventory management improved inventory tracking, simplified purchasing activities, reduced manual workload, and streamlined item retrieval, while recommending the integration of an automated QR-code generator to further enhance inventory tracking and retrieval. These findings support the adoption of QR-based inventory management and smart warehousing technologies in the proposed Supply Chain and Inventory Management module. 

23 

## **2.2 Analysis of Related Studies and Existing Systems** 

The reviewed studies and existing systems consistently demonstrate that digital supply chain and inventory management solutions improve operational efficiency by reducing manual processes, enhancing inventory visibility, and supporting informed decision-making. Lee (2021) emphasized that organizations implementing structured supply chain management (SCM) strategies achieved stronger organizational competencies and better operational performance than those relying on conventional practices. Similarly, Tao et al. (2024) proposed a data-driven inventory management model capable of dynamically adjusting inventory thresholds based on forecasted demand, thereby improving replenishment decisions while balancing inventory cost and service level. These studies collectively highlight that integrating supply chain strategies with data-driven inventory planning enables organizations to respond more effectively to operational requirements. However, Lee (2021) acknowledged that the findings were limited to Korean manufacturing firms, while Tao et al. (2024) focused primarily on inventory optimization algorithms rather than the development of an integrated operational information system. 

Several studies also examined the application of warehouse automation and QR- or barcode-based technologies in improving inventory accuracy and warehouse operations. Kubáňová et al. (2022) demonstrated 

24 

that barcode-supported warehouse processes reduced manual encoding, minimized inventory errors, simplified operational activities, and improved ordering efficiency. Likewise, Vaičiūtė and Katinienė (2025) identified warehouse automation, data verification, and storage-location management as critical factors in improving warehouse performance. Yaqin et al. (2024) further developed a QR Code-based inventory management system that enabled automatic QR generation, real-time inventory tracking, transaction logging, and inventory reporting, resulting in improved efficiency, transparency, and accountability. Despite these positive findings, the reviewed studies also recognized several limitations. Kubáňová et al. (2022) focused primarily on warehouse operations involving barcode technology, Vaičiūtė and Katinienė (2025) based their conclusions on a limited group of Lithuanian logistics experts, and Yaqin et al. (2024) concentrated mainly on inventory monitoring without addressing broader procurement and supplier management processes. 

The local studies similarly emphasized the importance of integrating procurement, inventory management, and warehouse operations into a centralized information system. Bautista and Young (2022) proposed a standardized replenishment template that generated reorder recommendations based on inventory thresholds, safety stock, and demand conditions, thereby reducing dependence on subjective replenishment decisions. Pabustan (2025) developed an Online Procurement and Inventory System 

25 

(OPIS) that integrated procurement, inventory management, supplier monitoring, and demand forecasting, resulting in measurable improvements in procurement efficiency, inventory control, and forecasting accuracy. Likewise, Pabustan and Concepcion (2026) introduced an integrated procurement platform that automated purchase requests, supplier evaluation, document tracking, inspection, and procurement workflows while improving data integrity and reducing processing delays. Anade et al. (2023) likewise demonstrated that replacing manual inventory processes with a computerized inventory management system improved real-time inventory tracking, reporting, and operational efficiency. These studies consistently show that integrating inventory, procurement, supplier management, and document monitoring into a single information system significantly enhances organizational productivity and operational effectiveness. 

Although the reviewed studies successfully addressed specific supply chain and inventory management challenges, most concentrated on operational areas such as inventory replenishment, warehouse automation, procurement management, QR-based inventory tracking, or supplier evaluation. Existing systems generally focused on solving the requirements of individual organizations and did not provide a comprehensive solution that integrates inventory management, procurement and purchase order management, supplier management, smart warehousing, QR-based data capture, document tracking and logistics records, and asset issuance 

26 

within a single supply chain platform. Furthermore, several studies recommended replacing spreadsheet-based processes with centralized database systems, improving system usability, strengthening organizational integration, and expanding automation to support more efficient workflows. These observations indicate an opportunity to develop a more comprehensive Supply Chain and Inventory Management (SCIM) module that consolidates these interconnected functions into a unified system specifically designed for agencies. As part of the ISMERS architecture, the proposed SCIM module seeks to address these identified gaps by providing an integrated platform that supports end-to-end supply chain operations, real-time inventory visibility, QR-enabled warehouse transactions, centralized procurement and supplier management, and seamless integration with other organizational modules. 

## **2.3 Agile Scrum Methodology** 

Agile Scrum is a lightweight framework that helps individuals, teams, and organizations generate value by developing adaptive solutions for complex problems (Schwaber & Sutherland, 2020). Rather than prescribing a complete software development methodology, Scrum defines only the essential elements required to implement its framework, allowing teams to 

27 

adapt its practices according to project needs. Scrum is founded on empiricism and lean thinking and follows an iterative and incremental approach that improves predictability while reducing development risks. It also emphasizes transparency, inspection, and adaptation, enabling continuous evaluation and improvement throughout software development (Schwaber & Sutherland, 2020). 

The Scrum framework is carried out by a Scrum Team composed of one Product Owner, one Scrum Master, and Developers, each with specific responsibilities (Schwaber & Sutherland, 2020). Scrum Teams are crossfunctional and self-managing, allowing members to collaborate effectively while organizing their own work. In addition, Scrum promotes five core values—Commitment, Focus, Openness, Respect, and Courage—which encourage teamwork, accountability, and continuous improvement during software development (Schwaber & Sutherland, 2020). 

Software development in Scrum is organized into short iterative cycles called Sprints, where ideas are transformed into valuable software increments (Schwaber & Sutherland, 2020). Each Sprint begins with Sprint Planning to determine the Sprint Goal and the work to be completed. During the Sprint, Daily Scrum meetings monitor progress and allow necessary adjustments to the Sprint Backlog. At the end of each Sprint, the Sprint Review evaluates completed work, while the Sprint Retrospective identifies improvements for future Sprints. Scrum also uses the Product Backlog, 

28 

Sprint Backlog, and Definition of Done to organize requirements, manage Sprint activities, and ensure completed work satisfies quality standards (Schwaber & Sutherland, 2020). 

The Agile Scrum methodology is appropriate for developing the proposed Supply Chain and Inventory Management (SCIM) module because it supports the incremental development of interconnected system components. Through successive Sprints, each component can be planned, implemented, tested, and refined before integration into the overall system. This iterative approach enables the development team to respond to stakeholder feedback, accommodate changing requirements, and continuously improve software quality, making Scrum a suitable methodology for implementing the proposed SCIM module. 

## **2.4 Emerging Technologies, Intelligent Systems, and Standard** 

## **In Modern Information Systems** 

Modern information systems increasingly rely on emerging technologies, intelligent systems, and internationally recognized standards to improve organizational efficiency, support informed decision-making, and ensure the development of secure, reliable, and scalable software solutions. These technologies enable organizations to integrate business processes, 

29 

automate operational activities, analyze large volumes of data, and respond more effectively to changing business requirements. At the same time, established standards and frameworks provide guidance for maintaining software quality, protecting information assets, safeguarding personal data, and managing cybersecurity risks. In this study, these technologies and standards serve as the technological and conceptual foundation for the proposed Supply Chain and Inventory Management (SCIM) module within the Integrated Service Management and Enterprise Resource System (ISMERS), supporting the development of a modern, intelligent, secure, and maintainable enterprise information system. 

## **2.4.1 Microservices Architecture** 

Microservice Architecture has become an important foundation for digital transformation because it enables organizations to develop systems that are agile, scalable, resilient, and aligned with business objectives (Abd-Elwahab et al., 2023). By decomposing applications into smaller independent services, organizations can adopt new technologies more efficiently, respond to changing business requirements, and continuously improve individual system components without disrupting the entire enterprise application (Abd-Elwahab et al., 2023). Enterprise architects also use Microservice Architecture to support cloud strategies, DevOps practices, 

30 

and data integration while ensuring that technical capabilities remain aligned with organizational goals (Abd-Elwahab et al., 2023). In the proposed study, the Supply Chain and Inventory Management (SCIM) module is designed using Microservice Architecture, where each functional submodule — Smart Warehousing System (SWS), Inventory Management System (IMS), Procurement and Sourcing Management (PSM), Supplier/Vendor Management (SVM), Purchase Order Management (POM), and Document Tracking and Logistics Records System (DTRS) — is implemented as an independent microservice. Each microservice manages its own data, exposes its own API endpoints, and communicates with other SCIM microservices and the broader ISMERS modules through a centralized API Gateway, ensuring scalability, fault isolation, and maintainability across the enterprise system. 

## **2.4.2 Data Analytics and Business Intelligence** 

In recent years, Business Analytics has become an important extension of Business Intelligence by enabling organizations to extract meaningful insights from large volumes of data (Liu et al., 2023). Through analytical models and algorithms, organizations can integrate data from multiple sources to identify trends, optimize decisions, and improve operational performance (Liu et al., 2023). Data visualization further transforms analytical 

31 

results into understandable charts and dashboards that support informed business decisions, while supply chain management has become one of the major application areas of business analytics (Liu et al., 2023). In the proposed Supply Chain and Inventory Management (SCIM) module, Data Analytics and Business Intelligence support real-time dashboards and analytical reports that give users direct visibility into inventory levels, stock movements, procurement activity, supplier performance, and warehouse transactions. These analytics are built directly from live transaction data, meaning the reports reflect actual system activity rather than manually compiled summaries, supporting more informed and timely decision-making across supply chain operations. 

## **2.4.3 Cybersecurity** 

Cybersecurity is an essential component of modern information systems because it enables organizations to manage and reduce risks associated with the processing, storage, and exchange of digital information. The National Institute of Standards and Technology (NIST, 2024) states that the Cybersecurity Framework (CSF) 2.0 provides organizations with a flexible approach for understanding, assessing, prioritizing, and managing cybersecurity risks according to their operational requirements. The frame- 

32 

work further organizes cybersecurity activities into six core functions—Govern, Identify, Protect, Detect, Respond, and Recover—which should be implemented continuously to strengthen an organization's cybersecurity posture throughout the system lifecycle (NIST, 2024). The framework also emphasizes that cybersecurity supply chain risk management is critical because organizations operate within complex and interconnected supply chain ecosystems (NIST, 2024). Complementing these principles, Republic Act No. 10173 or the Data Privacy Act of 2012 requires organizations to implement appropriate safeguards that ensure the confidentiality of personal information and prevent unauthorized access or misuse. In the proposed Supply Chain and Inventory Management (SCIM) module, cybersecurity is implemented through session-based authentication with Multi-Factor Authentication (MFA) and One-Time Password (OTP) verification for high-security actions, Role-Based Access Control (RBAC) to restrict system access based on user responsibilities, and data encryption to protect sensitive inventory, procurement, and supplier information during storage and transmission. These measures align with the six core functions of the NIST CSF 2.0 framework and support compliance with the Data Privacy Act of 2012 by ensuring that personal and organizational information is safeguarded throughout system operations. 

33 

## **2.4.4 Data Privacy** 

The Data Privacy Act of 2012 establishes the protection of personal information as a national policy, recognizing the importance of securing personal data processed within information and communication systems in both the public and private sectors (Republic Act No. 10173, 2012). The Act defines personal information as any data from which the identity of an individual can be directly or reasonably ascertained, emphasizing the need to protect such information throughout its processing (Republic Act No. 10173, 2012). It further requires organizations to process personal information according to the principles of transparency, legitimate purpose, and proportionality, while ensuring that personal information is processed only under lawful conditions established by the Act (Republic Act No. 10173, 2012). In addition, organizations remain responsible for implementing appropriate safeguards that maintain the confidentiality of personal information and prevent unauthorized access or misuse (Republic Act No. 10173, 2012). Accordingly, the proposed Supply Chain and Inventory Management (SCIM) module incorporates appropriate privacy measures, including controlled access, secure processing, and protection of employee, supplier, and user information in compliance with the requirements of the Data Privacy Act of 2012. 

34 

## **2.4.5 Software Quality Standards** 

Software quality is an essential consideration in developing information systems because high-quality information and communication technology (ICT) products provide value to stakeholders while minimizing potential risks and negative consequences (ISO/IEC 25010:2023). The standard further emphasizes that specifying and evaluating software quality requirements are fundamental to ensuring that a product satisfies stakeholder expectations throughout its development and use (ISO/IEC 25010:2023). To support this objective, ISO/IEC 25010 defines a product quality model composed of nine quality characteristics that serve as the basis for specifying, measuring, and evaluating software quality across the product lifecycle (ISO/IEC 25010:2023). Among these characteristics, functional suitability ensures that a software product provides the functions required by its intended users under specified operating conditions (ISO/IEC 25010:2023). Accordingly, the proposed Supply Chain and Inventory Management (SCIM) module adopts the ISO/IEC 25010 quality model as a reference for designing and evaluating a system that effectively supports inventory management, procurement, supplier management, smart warehousing, and document tracking while meeting stakeholder requirements. 

35 

## **2.4.6 Cloud Computing** 

Cloud computing has become an important technology that enables organizations of different sizes to adopt information and communication technology solutions that align with their operational requirements and strategic objectives (Bajdor, 2024). The technology enhances operational flexibility, reduces costs, and supports innovation, making it an essential component of digital transformation within modern enterprises (Bajdor, 2024). Furthermore, cloud computing can be integrated with other digital technologies, including Artificial Intelligence, data analytics, and the Internet of Things, to support more efficient business processes and organizational operations (Bajdor, 2024). In the proposed Supply Chain and Inventory Management (SCIM) module, cloud computing supports the scalable deployment of the system within the broader ISMERS architecture. This means the system can scale individual microservices independently during peak operations, maintain availability across multiple agency locations, and support integration with the Business Intelligence and Analytics System for enterprise-wide reporting without requiring significant on-premise infrastructure investment. 

## **2.5 DevOps Culture and CI/CD Practices** 

36 

DevOps is a collaborative software engineering approach that combines development, testing, and operations through continuous practices to improve software development and delivery (Amaro et al., 2024). It emphasizes communication, collaboration, and continuous improvement throughout the software life cycle while enabling organizations to deliver software more quickly without compromising quality and reliability (Amaro et al., 2024). DevOps also incorporates technical capabilities such as Continuous Integration (CI), Continuous Delivery (CD), version control, automation, and continuous monitoring to support efficient and reliable software releases (Amaro et al., 2024). In the proposed study, DevOps practices support the Agile Scrum development process using Git for version control, GitHub for collaborative source code management, and GitHub Actions for automating Continuous Integration and Continuous Delivery (CI/CD) workflows, thereby improving development efficiency and software quality. 

## **2.6 Enterprise Architecture & System Integration** 

Enterprise Architecture provides a structured approach for organizing business processes, applications, data, and technology into an integrated environment that supports organizational goals and adapts to changing business requirements (The Open Group, 2022). It has become 

37 

increasingly important because it helps organizations manage technological complexity, align information systems with business strategies, and improve digital transformation initiatives (Alghamdi, 2024). Complementing Enterprise Architecture, system integration enables multiple enterprise systems to exchange data and business logic efficiently, with REST APIs serving as a lightweight and widely adopted communication mechanism among distributed applications (Banerjee, 2024). In the proposed study, Enterprise Architecture serves as the conceptual foundation for the Integrated Service Management and Resource Enterprise System (ISMERS), while REST API–based system integration enables coordinated communication among enterprise modules, including the Supply Chain and Inventory Management (SCIM) module, to support efficient and integrated business operations. 

## **2.7 Conceptual Framework** 



<!-- Start of picture text -->
INPUT PROCESS OUTPUT<br>+ Stakeholder Requirements Adapted Agile Scrum Integrated Supply Chain and Inventory<br>+ Review of Literature Development Process Management (SCIM) Module<br>+ Related Studies within ISMERS<br>+ Agile Scrum Methodology + Requirements Analysis ———><br>+ Emerging Technologies + Sprint Planning + Smart Warehousing<br>+ Industry Standards + System Design + Inventory Management<br>+ Module Development + Procurement & Sourcing Management<br>* System Integration + Supplier / Vendor Management<br>*Testing + Purchase Order Management<br>+ Sprint Review * Document Tracking & Logistics Records<br>+ Sprint Retrospective<br>Figure 1. Conceptual Framework<br><!-- End of picture text -->

38 

The conceptual framework of the study is presented using the Input– Process–Output (IPO) model, which illustrates the overall flow of developing the proposed Supply Chain and Inventory Management (SCIM) module. The inputs consist of stakeholder requirements, the review of related literature and studies, the Agile Scrum methodology, emerging technologies, and applicable industry standards that serve as the foundation of the study. These inputs are transformed through the adapted Agile Scrum development process, which includes requirements analysis, sprint planning, system design, module development, system integration, testing, sprint review, and sprint retrospective. The output of this process is the proposed integrated Supply Chain and Inventory Management (SCIM) module within the Integrated Service Management and Enterprise Resource System (ISMERS), consisting of Smart Warehousing, Inventory Management, Procurement and Sourcing Management, Supplier/Vendor Management, Purchase Order Management, and Document Tracking and Logistics Records. 

## **2.8 Theoretical Paradigm** 

39 



<!-- Start of picture text -->
THEORETICAL FOUNDATIONS<br>Concepts | Studies | Technologies | Standards<br>NT EMERGING TECHNOLOGIES & SOFTWARER ENGINEERING<br>METHODOLOGY INTELLIGENT SYSTEMS NISTGN)TANDAI CSF 2.0 PRACTICES AND ARCHITECTURE<br>UBthodologymye Data AnalyticsMiroserviooCloud andComputing Business Archiiecture Inteligence pata PrnSTHe EaehlhCSF 2° 179)  d DevOpsEnterpriseCulture ArchitectureIntegrationand CUCD & SystemPractices<br>PROPOSED SUPPLY CHAIN & INVENTORY MANAGEMENT (SCIM) MODULE<br>‘Smart Warehousing | Inventory Management | Procurement & Sourcing Management | Supplier<br>‘Management | Purchase Order Management | Document Tracking & Logistics Records / Vendor<br>(Integrated ServiceINTEGRATED ManagementWITHINAnd Enterprise ISMERS Resource System)<br>Figure 2. Theoretical Paradigm<br><!-- End of picture text -->

The theoretical paradigm illustrates the concepts, technologies, methodologies, and standards that collectively provide the foundation for the proposed Supply Chain and Inventory Management (SCIM) module. It shows that the study is grounded on the review of related literature and studies, from which the development methodology, emerging technologies and intelligent systems, software engineering practices and architecture, and applicable standards were identified. These theoretical foundations guided the design and implementation of the proposed SCIM module, which is integrated within the Integrated Service Management and Enterprise Resource System (ISMERS). The paradigm demonstrates that the proposed system is supported by established software engineering principles, modern technologies, and recognized standards to ensure that it addresses organizational requirements while remaining scalable, integrated, secure, and maintainable. 

40 

41 

# **CHAPTER 3** 

# **METHODOLOGY AND PROJECT MANAGEMENT** 

This chapter presents the project management approach and technical methodologies employed in the development of the Development and Implementation of a Supply Chain and Inventory Management System for Agencies with Smart Warehousing System and QR Scanner. The chapter describes the adapted Agile Scrum Framework used to organize and manage the software development process, including team roles, Scrum events, artifacts, and development tools. It also discusses the architectural design decisions that support the implementation of the system, particularly the adoption of a microservices architecture and its core architectural patterns. Furthermore, the chapter explains the development, operations, and quality assurance methodologies, including the DevOps toolchain, CI/CD pipeline design, and testing strategy. Finally, it presents the innovation framework that guides the integration of key system features into the proposed system. These features include smart warehousing, QR code-based inventory planning, and inventory analytics. 

## **3.1 The Adapted Agile Scrum Framework** 

42 



<!-- Start of picture text -->
(i PROJECTClient and StakeholderREQUIREMENTS Needs __<br>UPDATED PRODUCT BACKLOG PRODUCT BACKLOG<br>Reprioritized based on feedback and new Priortized list of features and<br>insights requirements<br>SPRINTTeam reflects RETROSPECTIVEandanidentifies Lf NEXTREPEATFORSPRINT TeamSPRINTselects backlog PLANNING items and<br>improvements aw py) defines the Sprint Goal<br>SPRINT REVIEW &<br>STAKEHOLDER FEEDBACK rile arch eatcan<br>poate gears Tasks and plan for the Sprint<br>improvement<br>SPRINT EXECUTION<br>PRODUCT INCREMENT Design<br>Usable System increment Development<br>Testing<br>KN DAILYIntegrationSCRUM<br>Daily coordination throughout the Sprint<br>Figure 3. Agile Scrum Framework<br><!-- End of picture text -->

Our team adopted an Agile Scrum Framework, tailored to fit the scale of our five-member team and the academic timeline of our capstone project, to manage the coordinated development of the Supply Chain and Inventory Management (SCIM) submodules. Scrum was selected because it accommodates evolving stakeholder requirements and supply chain and inventory management processes while enabling regular feedback and the 

43 

incremental delivery of functional system features throughout the development lifecycle, rather than only upon project completion. 

To suit the project's academic schedule, the standard Scrum framework was adapted into streamlined one- to two-week Sprints. This approach enabled continuous planning, development, testing, and demonstration of completed system functionalities to the project adviser and stakeholders. Through this iterative process, the team was able to evaluate each Sprint's progress, incorporate feedback, and continuously improve the quality of the proposed system while ensuring that development remained aligned with the overall objectives of the ISMERS project. 

## **3.1.1 Team Roles and Responsibilities** 

The development team adopted specific Scrum roles to effectively distribute responsibilities and promote collaboration throughout each Sprint. These roles were based on standard Scrum practices but were adapted to suit the academic and technical requirements of the capstone project. Table 1 presents the Scrum roles assigned within the five-member development team. 

**Table 1.** 

_Roles and Responsibilities_ 

|**Role**|**Assigned To**<br>**Responsibility**|
|---|---|



44 

|Product Owner||Represents the client and end<br>users by providing system re-<br>quirements, validating Sprint<br>deliverables,<br>and<br>offering<br>feedback throughout the de-<br>velopment process.|
|---|---|---|
|Scrum Master|Dleiszar Jeisalther<br>Lagariza|Facilitates Scrum ceremonies,<br>removes development impedi-<br>ments, promotes collabora-<br>tion, and ensures that the<br>team follows Agile Scrum<br>practices throughout the pro-<br>ject.|
|Development Team|Shan Cai O. Conag<br>Joella J. Gernale<br>Gerry Mae Joy T. Ra-<br>moso<br>Zarah Jane G. Sotto<br>Franie Joy A. Valiente<br>(Team Leader)|Responsible for designing, de-<br>veloping, integrating, testing,<br>and documenting SCIM mod-<br>ule, including the SWS, IMS,<br>PSM, SVM, POM, and DTRS,<br>as well as implementing the<br>QR<br>code–based<br>inventory<br>tracking and smart warehous-<br>ing functionalities.|



## **3.1.2 Scrum Events** 

The development team adopted the core Scrum events to provide a structured and iterative process for the development of the Supply Chain and Inventory Management (SCIM) module. Each Sprint was planned to run for two weeks and followed a recurring cycle consisting of Sprint Planning, Daily Scrum, Sprint Review, and Sprint Retrospective. These events enabled the team to establish development priorities, monitor progress, evaluate completed system functionalities, gather feedback, and identify improvements for succeeding Sprints. 

45 

At the beginning of each Sprint, Sprint Planning was conducted to establish the Sprint Goal and select relevant items from the Product Backlog for inclusion in the Sprint Backlog. Throughout the Sprint, Daily Scrum meetings were used to monitor progress and identify impediments affecting development. At the end of the Sprint, the Sprint Review provided an opportunity to present and evaluate the completed system Increment with the project adviser and relevant stakeholders, while the Sprint Retrospective allowed the development team to assess its working practices and determine improvements for the succeeding Sprint. This recurring process supported the incremental development, testing, integration, and documentation of the SCIM module while maintaining alignment with the overall objectives of the ISMERS project. Table 2 presents the Sprint Cycle and its corresponding schedule, objectives, and planned deliverables. 

**Table 2.** 

### _Sprint Cycle_ 

|**Scrum**<br>**Event**|**Schedule**|**Objectives**|**Deliverables**|
|---|---|---|---|
|Sprint<br>Planning|At the begin-<br>ning of each<br>2-week<br>Sprint|The development team re-<br>views the Product Backlog and<br>identifies the SCIM user sto-<br>ries and functionalities to be<br>addressed during the Sprint.<br>Based on their priority and the<br>team's<br>capacity,<br>selected<br>backlog items are organized<br>into the Sprint Backlog. The<br>team establishes the Sprint<br>Goal and determines the de-|Sprint Goal<br>Product Backlog<br>containing se-<br>lected user sto-<br>ries and develop-<br>ment tasks|



46 

|||velopment, integration, test-<br>ing, and documentation tasks<br>necessary to achieve it.||
|---|---|---|---|
|Daily<br>Scrum|During the<br>Sprint|The development team con-<br>ducts brief meetings to monitor<br>progress toward the Sprint<br>Goal. Members discuss com-<br>pleted and upcoming tasks<br>and identify impediments re-<br>lated to SCIM development,<br>such as database, interface,<br>QR-based functionality, sys-<br>tem integration, testing, or<br>documentation concerns. Nec-<br>essary adjustments are coor-<br>dinated to keep the Sprint work<br>on track.|Updated Sprint<br>Backlog<br>Identified hin-<br>drance and nec-<br>essary task ad-<br>justments|
|Sprint<br>Review|At the end of<br>each Sprint|The development team pre-<br>sents the completed SCIM<br>functionalities to the project<br>adviser and relevant stake-<br>holders. The developed Incre-<br>ment is evaluated based on<br>the Sprint Goal and project re-<br>quirements.<br>Feedback,<br>re-<br>quested modifications, and<br>newly identified requirements<br>are documented and consid-<br>ered for inclusion or reprioriti-<br>zation in the Product Backlog.|Reviewed System<br>Increment<br>Documented<br>Stakeholder<br>Feedback<br>Updated Product<br>Backlog|
|Sprint<br>Retro-<br>spective|After the<br>Sprint Re-<br>view and be-<br>fore the suc-<br>ceeding<br>Sprint|The development team evalu-<br>ates how the Sprint was car-<br>ried out by discussing effective<br>practices, encountered difficul-<br>ties, collaboration issues, and<br>areas for improvement. The<br>team determines adjustments<br>to its development, testing, in-<br>tegration, documentation, and<br>task-management practices to<br>improve<br>the<br>succeeding<br>Sprint.|Documented im-<br>provement ac-<br>tions and agreed<br>adjustments for<br>the succeeding<br>Sprint|



## **3.1.3 Scrum Artifacts** 

47 

The development team utilized Scrum artifacts to organize, prioritize, and monitor the work required for the development of the Supply Chain and Inventory Management (SCIM) module. The primary Scrum artifacts adopted in the project were the Product Backlog, Sprint Backlog, and Increment. These artifacts provided transparency regarding the system requirements, the work selected for each Sprint, and the functional system components produced throughout the development process. 

The Product Backlog was organized into several categories to distinguish the functional user stories of the SCIM module from requirements concerning information security, standards, system integration, and analytics. These categories included the Product Backlog for user stories, EIS Information Security, EIS Standards, EIS Integration, Analytics, and EIS Analytics. During Sprint Planning, prioritized Product Backlog items were selected and organized into the Sprint Backlog based on the established Sprint Goal and the development team's capacity. 

Throughout each Sprint, the selected work was visually monitored through the Scrum Board, where tasks progressed according to their development status. A Burndown Chart was also used to represent the planned remaining work throughout the Sprint and provide a baseline for monitoring development progress. The completed and usable SCIM functionalities produced during a Sprint constituted the Increment, which was 

evaluated during the Sprint Review before succeeding development activities were undertaken. The following tables and figure present the Scrum artifacts and supporting project-management representations adopted for the development of the proposed system. 

**Table 3.** _Product Backlog (User Stories)_ 

|**User No.**|**User Story**<br>**Smart Warehousing Sy**<br>|**Priorities**<br>**stem (SWS)**|**Hours**<br>|**Status**|
|---|---|---|---|---|
|U - 001|As an Admin, I want to securely<br>log into the system.<br>_Create a secure login page and_<br>_setup role-based access._|High||To do|
|U - 002|As an Inventory Manager, I want to<br>register new tech infrastructure<br>items (laptops, headsets,<br>webcams).<br>_Build an Asset Registration Form._|<br>High||To do|
|U - 003|As a Warehouse Staff, I want to<br>automatically generate unique<br>QR/Barcodes for each technology<br>tool.<br>_Integrate QR code generation and_<br>_label printing modules._|High||To do|
|U - 004|As a Recruitment Officer, I want<br>to allocate a specific "Tech Kit" or<br>supply set to a hired candidate's<br>profile.<br>_Build an Equipment-to-Candidate_<br>_matching feature. _|High||To do|
|U - 005|As an Operations Manager, I want<br>to view a real-time tracking dash-<br>board showing which assets are in<br>transit, deployed, or in storage.|High||To do|



49 

||_Design and code the Live Asset_<br>_Tracking Dashboard._|||
|---|---|---|---|
|U - 006|As a Procurement Officer, I want to<br>receive automated low-stock alerts<br>for common deployment supplies<br>(e.g., standard headsets, company<br>uniforms).<br>_Implement threshold triggers and_<br>_emailor in-app notifications. _|Medium|To do|
|U - 007|As an HR Coordinator, I want the<br>system to auto-generate an "Asset<br>Return Checklist" when a re-<br>cruit's contract is ending.<br>_Develop a contract-end trigger and_<br>_automated offboarding checklist_<br>_workflow._|Medium|To do|
|U - 008|As an IT Support Staff, I want to<br>log and update the condition status<br>(Brand New, Defective, Repaired)<br>of returned tools.<br>_Create an Asset Condition update_<br>_interface and log history._|Medium|To do|
|U - 009|As a Finance Officer, I want to<br>generate an infrastructure cost re-<br>port grouped by corporate clients.<br>_Create client-wise asset deploy-_<br>_ment reports with CSV/PDF export_<br>_options._|Medium|To do|
||As a Purchasing Manager, I want<br>to store IT vendor profiles and war-<br>ranty expiration dates for our smart|||
|U - 010|assets.|Low|To do|
||_Build a Supplier Registry module_<br>_with warranty expiration alerts. _<br>**Inventory Management**<br>|**System (IMS)**||
||As a Warehouse Worker, I want to<br>|||
|U – 011|scan a product's QR code to pull<br>up its full stock profile and expiry<br>date.|High|To do|



50 

|U – 012|As an Inventory Clerk, I want to be<br>able to look at a real-time dash-<br>board with the total on hand, for<br>stock across agency categories, so<br>I have the right numbers, even<br>when things shift.|High|To do|
|---|---|---|---|
|U - 013|As an Inventory Manager, I want to<br>set minimum stock limits (reorder<br>points) for the critical agency<br>items, to get automated alerts<br>when stock goes low, rather than<br>notice it too late.|High|To do|
|U - 014|As an Agency Staff Member, I<br>want to submit a digital stock req-<br>uisition request, so I can ask for<br>specific equipment or items for my<br>department, in a cleaner way than<br>paper,honestly.|High|To do|
|U - 015|As an Inventory Supervisor, I need<br>to approve or refuse internal stock<br>requisition requests so that asset<br>distribution stays strictly con-<br>trolled, basically never loose.|High|To do|
|U - 016|As an Inventory Clerk, I want to log<br>stock adjustments manually with<br>mandatory reason notes, so dam-<br>aged, or lost, are properly ac-<br>counted for.|Medium|To do|
|U – 017|As an Auditor, I want to export<br>stock valuation reports (e.g., FIFO<br>or Average Cost methods) so that I<br>can file compliant monthly financial<br>audits.|Medium|To do|
||As an Auditor, I want to retrieve a<br>full item transaction his-|||
|U - 018|tory log, showing each modification<br>in stock levels from creation<br>through disposal.|High|To do|
||<br>As an inventory manager, I want to<br>run a daily automated script|||
|U - 019|to sync up our local warehouse in-<br>ventory totals with the agency pri-<br>mary cloud server, kind like mir-<br>ror it every day.|High|To do|



51 

|U - 020|As an Inventory Clerk, I want to fil-<br>ter and search for items using mul-<br>tiple tags (SKU, Name, Category,<br>|Low|To do|
|---|---|---|---|
||Availability Status) to locate rec-<br>ords quickly.<br>**Procurement & Sourcing Ma**<br>|**nagement (PSM)**||
|U - 021|As a purchasing agent, I want to<br>create a digital Request for Pro-<br>posal (RFP) for new background<br>check vendors so that we gather<br>standardized quotes.|High|To do|
|U - 022|As a department head, I want<br>to submit a digital purchase requi-<br>sition for new testing software so<br>that managementcan review it.|High|To do|
|U - 023|As a finance manager, I want<br>to configure a multi-level approval<br>workflow for orders exceeding<br>₱50,000 so that budget limits are<br>enforced.|Medium|To do|
|U - 024|As a buyer, I want to compare<br>three vendor quotes side-by-<br>side so that I can select the most<br>cost-effective candidate screening<br>service.|Low|To do|
|U - 025|As an executive, I want to approve<br>or reject procurement requests via<br>email buttons so that I don't have<br>to log into the ERP every time.|Low|To do|
|U - 026|As a buyer, I want to convert an<br>approved requisition directly into a<br>draft purchase request so that data<br>entry is minimized.|Low|To do|
||As a procurement lead, I want to|||
|U - 027|track sourcing project deadlines so<br>that software contract renewals<br>happen on time.|Medium|To do|
|U - 028|<br>As a compliance officer, I want to<br>enforce mandatory budget checks<br>prior to requisition submission so<br>that departments don't overspend.|High|To do|
|U - 029|As a purchasing agent, I want to<br>save customprocurement tem-|Medium|To do|



52 

||plates for recurring annual soft-<br>ware purchases so that I can reuse<br>them.|||
|---|---|---|---|
|U - 030|As a team leader, I want a sourc-<br>ing dashboard so that I can see<br>where our hirin process slows|Medium|To do|
||g<br>down.<br>**Supplier / Vendor Manag**<br>|**ement (SVM)**||
|U - 031|As a Procurement Officer, I want to<br>register a new Supplier/Vendor so<br>that they can provide goods and/or<br>services to the agency.<br>_Supplier/Vendor Registration Form_|High|To do|
|U - 032|As a Procurement Officer, I want to<br>manage Supplier/Vendor profiles<br>so that company information re-<br>mains accurate and up to date.<br>_Supplier/Vendor Profile Manage-_<br>_ment Page_|High|To do|
|U - 033|As a Procurement Manager, I want<br>to accredit or reject Supplier/Ven-<br>dor applications so that only quali-<br>fied business partners can transact<br>with the agency.<br>_Supplier/Vendor Accreditation_<br>_Workflow_|High|To do|
|U - 034|As a Procurement Officer, I want to<br>upload and manage Supplier/Ven-<br>dor business documents so that le-<br>gal and compliance requirements<br>are maintained.<br>_Supplier/Vendor Document Man-_<br>_agement Feature_|High|To do|
|U - 035|As a Procurement Officer, I want to<br>search and filter Supplier/Vendor<br>records so that I can quickly find<br>qualified business partners.<br>_Supplier/Vendor Search and Filter_<br>_Page_|High|To do|



53 

|U - 036|As a Procurement Officer, I want to<br>assign products or services to<br>each Supplier/Vendor so that Pro-<br>curement can identify the appropri-<br>ate business partner for every pur-<br>chase request.<br>_Supplier/Vendor Product & Service_<br>_Catalog_|High|To do|
|---|---|---|---|
|U - 037|As a Procurement Manager, I want<br>to evaluate Supplier/Vendor perfor-<br>mance so that future procurement<br>decisions are based on delivery<br>performance, quality, and reliabil-<br>ity.<br>_Supplier/Vendor Performance_<br>_Evaluation Form_|High|To do|
|U - 038|As a Procurement Manager, I want<br>to activate, deactivate, suspend, or<br>blacklist Supplier/Vendor accounts<br>so that only qualified business<br>partners can receive Purchase Or-<br>ders.<br>_Supplier/Vendor Status Manage-_<br>_ment Feature_|High|To do|
|U - 039|As a Procurement Manager, I want<br>to view the complete transaction<br>history of each Supplier/Vendor so<br>that I can review previous quota-<br>tions, Purchase Orders, deliveries,<br>and performance before selecting<br>them.<br>_Supplier/Vendor Transaction His-_<br>_tory Page_|Medium|To do|
|U - 040|As a Procurement Manager, I want<br>to generate Supplier/Vendor re-<br>ports so that management<br>can monitor accreditation status,<br>supplier performance, business<br>categories, and transaction sum-<br>maries.|Medium|To do|



54 

||_Supplier/Vendor Reports Dash-_<br>_bd_|||
|---|---|---|---|
||_oar_<br>**Purchase Order Manage**<br>|**ment (POM)**||
|U - 041|As a procurement officer, I want<br>you to create a digital purchase or-<br>der with supplier details and item<br>quantities. So that I can officially<br>request stock from vendors.<br>_Create PO generation form._|High|To do|
|U - 042|As an agency admin, I want to re-<br>view and digitally approve or reject<br>pending purchase orders. So that<br>we can control budget and inven-<br>tory expenditures.<br>_Create PO approval workflow_|High|To do|
|U - 043|As a warehouse manager, I want<br>the system to automatically gener-<br>ate unique QR codes for each ap-<br>proved item in a PO. So that items<br>are prepped for smart tracking be-<br>fore they arrive.<br>_Create QR code generator linked_<br>_to POs._|High|To do|
|U - 044|As a warehouse receiver, I want to<br>scan incoming shipments using a<br>QR scanner to match them against<br>the open PO. So that I can ver-<br>ify we received exactly what was<br>ordered.<br>_Create QR scanning & PO verifica-_<br>_tion logic._|High|To do|
|U - 045|As an inventory manager, I want<br>the system to automatically update<br>inventory levels when a PO is<br>scanned and received. So that<br>stock levels are accurate in real-<br>time without manual data entry.<br>_Create automated stock update_<br>_triggers._|High|To do|



55 

|U - 046|As a procurement officer, I want to<br>track the real-time status of a PO<br>(e.g., Pending, Shipped, Partially<br>Received, Completed). So that I<br>have visibility over the supply<br>chain pipeline.<br>_Create PO status tracking dash-_<br>_board. _|Medium|To do|
|---|---|---|---|
|U - 047|As a warehouse receiver, I want<br>the system to automatically flag<br>discrepancies between ordered<br>quantities and scanned received<br>quantities. So that I can easily log<br>damaged or missing items.<br>_Create discrepancy logging and_<br>_alerting feature._|Medium|To do|
|U - 048|As a smart warehouse system,<br>I want to suggest optimal shelf lo-<br>cations for items upon PO receipt<br>based on item category. So that<br>the put-away process is opti-<br>mized for the warehouse staff.<br>_Create smart location placement_<br>_algorithm._|Medium|To do|
|U - 049|As an agency auditor, I want to ex-<br>port completed purchase orders<br>and their receiving logs into PDF<br>or Excel formats. So that we re-<br>main compliant with reporting<br>standards.<br>_Create data export fea-_<br>_ture for POs._|Low|To do|
|U - 050|As a procurement planner,I want to<br>view an automated supplier perfor-<br>mance report based on PO fulfill-<br>ment times and accuracy. So that<br>we can evaluate vendor reliability<br>over time.<br>_Create vendor analytics dash-_<br>_board._|Low|To do|



56 

|**Doc**|**ument Tracking & Logistics Recor**|**ds Tracking**|**System (DTRS)**|
|---|---|---|---|
|U - 051|As a Warehouse Manager, I want<br>to archive completed documents<br>so that inactive records remain or-<br>ganized but accessible for future<br>reference.<br>_Document Archive Feature_|Medium|To do|
|U - 052|As a Procurement Officer, I want<br>every procurement document to<br>have a unique tracking number so<br>that documents can be easily mon-<br>itored throughout the procurement<br>process.<br>_Document Tracking Number Gen-_<br>_eration Feature_|High|To do|
|U - 053|As a Dispatch Rider, I want to scan<br>a document’s QR code to quickly<br>update its transit status to “Out for<br>Delivery”.|High|To do|
|U - 054|As an External Auditor, I want to<br>cross-reference a vehicle’s gate<br>pass with the exact QR inventory<br>list loaded onto that truck for vali-<br>dation.|Low|To do|
|U - 055|As a clerk, I want to log delivery<br>failures or customs delays so that<br>internal teams can adjust candi-<br>date start dates.|Low|To do|
|U - 056|As a finance controller, I want to<br>upload and categorize freight and<br>shipping invoices so that true<br>landed costs are calculated.|Low|To do|
|U - 057|As a recruiter, I want to add a<br>tracking number to a laptop deliv-<br>ery so that I can see when a new<br>hire gets their gear.|Medium|To do|
||As an operations lead, I want to<br>generate automated delivery con-|||
|U - 058|firmation emails to new hires so<br>that they know their gear has ar-<br>rived.|Low|To do|
|U - 059|As a manager, I want to log deliv-<br>ery delays or failed drop-offs so|Medium|To do|



57 

||that we can change the candi-<br>date's start date.|||
|---|---|---|---|
|U - 060|As a user, I want to preview at-<br>tached shipping PDFs directly in-<br>side the system interface so that<br>I don't have to download files lo-<br>cally.|Low|To do|



### **Table 4.** 

### _Product Backlog for Analytics_ 

|**Analytics No.**|**Analytics Story**|**Priorities**|**Hours**|**Status**|
|---|---|---|---|---|
|ASA - 1<br>|As an Inventory Manager, I<br>want to view a real-time inven-<br>tory level dashboard showing<br>current stock quantities, reorder<br>points, and low stock alerts for<br>all items so that I can make<br>timely replenishment decisions<br>before shortages occur.<br>_Real-Time Inventory Level_<br>_Dashboard_|High||To do|
|ASA - 2|As a Procurement Officer, I<br>want to view a procurement ac-<br>tivity summary showing pend-<br>ing, approved, and completed<br>purchase orders so that I can<br>monitor the status of all pro-<br>curement transactions at a<br>glance.<br>_Procurement Activity Summary_<br>_Report_|High||To do|
|ASA - 3|As a Procurement Manager, I<br>want to view a supplier perfor-<br>mance report showing delivery<br>accuracy, order fulfillment<br>rates, and transaction history<br>for each supplier so that I can<br>make informed decisions when<br>selecting vendors for future<br>purchases.|Medium||To do|



58 

||_Supplier Performance Report_|||
|---|---|---|---|
|ASA - 4|As an Inventory Manager, I<br>want to generate a stock move-<br>ment report showing all inven-<br>tory receipts, transfers, with-<br>drawals, and adjustments<br>within a specified period so that<br>I can track how inventory is be-<br>ing consumed and replenished.<br>_Stock Movement Report_|Medium|To do|
|ASA - 5|. As a Warehouse Manager, I<br>want to view a warehouse<br>transaction log showing all QR-<br>scanned receipts, storage ac-<br>tivities, and item retrievals so<br>that warehouse operations can<br>be monitored and reviewed for<br>accuracy.|Medium|To do|
||_Warehouse Transaction Log_|||



### **Table 5.** 

### _Product Backlog for EIS Information Security_ 

|**EIS No.**|**EIS Information Security**<br>**Story**|**Priorities**|**Hours**|**Status**|
|---|---|---|---|---|
|IS - 1|As a System Administrator, I<br>want users to authenticate their<br>identity before accessing the<br>system so that only authorized<br>personnel can use the Supply<br>Chain and Inventory Manage-<br>ment module_._<br>_User Authentication Feature_|High||To do|
|IS - 2|As a System Administrator, I<br>want to enforce multi-factor au-<br>thentication (MFA) with OTP<br>verification for high-security ac-<br>tions so that unauthorized ac-<br>cess is prevented even if login<br>credentials are compromised.|High||To do|



59 

||_Multi-Factor Authentication_<br>_(MFA/OTP) Feature_|||
|---|---|---|---|
|IS - 3|As a System Administrator, I<br>want to assign role-based ac-<br>cess controls to each user so<br>that employees can only ac-<br>cess the modules, records, and<br>transactions relevant to their<br>designated responsibilities.<br>_Role-Based Access Control_<br>_(RBAC) Feature_|High|To do|
|IS - 4|As a System Administrator, I<br>want sensitive data such as<br>supplier information, procure-<br>ment records, and inventory<br>data to be encrypted during<br>storage and transmission so<br>that confidential organizational<br>information is protected from<br>unauthorized access.<br>_Data Encryption Feature_|High|To do|
|IS - 5|As a System Administrator, I<br>want inactive user sessions to<br>automatically time out after a<br>defined period so that unat-<br>tended workstations cannot be<br>exploited for unauthorized ac-<br>cess.<br>_Session Timeout Feature_|Medium|To do|
|IS - 6|As a System Administrator, I<br>want to maintain a comprehen-<br>sive audit trail of significant sys-<br>tem activities so that changes<br>to inventory, procurement, and<br>supplier records can be re-<br>viewed and verified during au-<br>dits.<br>_System Audit Trail Feature_|Medium|To do|
|IS - 7|. As a System Administrator, I<br>want to monitor and review|Low|To do|



60 



|user login history so that suspi-|
|---|
|cious or unauthorized login at-|
|tempts can be identified and<br>acted upon promptly.|
|_Login History Monitoring Fea-_<br>_ture_|





### **Table 6.** 

### _Product Backlog for EIS Standards_ 

|**EIS Standard**<br>**No.**|**EIS Standards Story**|**Priorities**|**Hours**|**Status**|
|---|---|---|---|---|
|UI - 1<br>|As a System Administrator, I<br>want the SCIM module to follow<br>a consistent font family, color<br>scheme, and layout structure<br>so that the interface remains<br>uniform across all ISMERS<br>modules.<br>_UI/UX Consistency Standard_|High||To do|
|UI - 2<br>|As a System Administrator, I<br>want all forms, buttons, and<br>navigation elements across the<br>SCIM module to follow a stand-<br>ardized design so that users<br>can interact with the system in-<br>tuitively and consistently.<br>_Interface Design Standard_|High||To do|
|UI - 3<br>|As a System Administrator, I<br>want the SCIM module to be<br>responsive across different<br>screen sizes and devices so<br>that users can access the sys-<br>tem whether they are at a desk-<br>top workstation or a mobile de-<br>vice in the warehouse.<br>_Responsive Design Standard_|Medium||To do|
|UI - 4|As a System Administrator, I<br>want all system messages, la-<br>bels, and notifications within|Low||To do|



61 





|the SCIM module to follow a<br>consistent tone and terminol-<br>ogy so that users are not con-<br>fused by inconsistent language<br>across different parts of the<br>system.|
|---|
|_Language and Terminology_<br>_Standard_|



### **Table 7.** 

### _Product Backlog for EIS Integration_ 

|**EIS Integra-**<br>**tion No.**|**EIS Integration Story**|**Priorities**|**Hours**|**Status**|
|---|---|---|---|---|
|INT - 1|As a Procurement Officer, I<br>want the SCIM module to inte-<br>grate with the Financial Man-<br>agement System so that ap-<br>proved purchase orders and<br>procurement transactions are<br>automatically reflected in the<br>agency's budget and accounts<br>payable records.<br>_Financial Management System_<br>_Integration_|High||To do|
|INT - 2|As an Inventory Manager, I<br>want the SCIM module to inte-<br>grate with the Client Acquisi-<br>tion, Recruitment and Deploy-<br>ment module so that tech kits<br>and equipment assigned to de-<br>ployed candidates are automat-<br>ically recorded and tracked in<br>the inventory system.<br>_Deployment and Asset Issu-_<br>_ance Integration_|High||To do|
|INT - 3|As a Procurement Officer, I<br>want the SCIM module to inte-<br>grate with the Fleet and Trans-<br>portation Management module<br>so that delivery schedules and|Medium||To do|



62 

||shipment statuses are coordi-<br>nated between procurement<br>and fleet operations.<br>_Fleet and Transportation Inte-_<br>_gration_|||
|---|---|---|---|
|INT - 4|As an Operations Manager, I<br>want the SCIM module to send<br>real-time inventory, procure-<br>ment, and supplier data to the<br>Business Intelligence and Ana-<br>lytics System so that enter-<br>prise-wide dashboards reflect<br>accurate and up-to-date supply<br>chain information.<br>_Business Intelligence and Ana-_<br>_lytics Integration_|Medium|To do|
|INT - 5|. As an Inventory Manager, I<br>want the SCIM module to inte-<br>grate with the Facilities and Ad-<br>ministrative Management mod-<br>ule so that supplies and equip-<br>ment allocated to facilities are<br>properly recorded and moni-<br>tored in the inventory system.<br>_Facilities and Administrative_<br>_Management Integration_|Low|To do|



### **Table 8.** 

### _Product Backlog for EIS Analytics_ 

|**EIS Analytics**<br>**No.**|<br>**EIS Analytics Story**|**Priorities**|**Hours**|**Status**|
|---|---|---|---|---|
|EA - 1|As an Operations Manager, I<br>want the Business Intelligence<br>and Analytics System to gener-<br>ate enterprise-wide supply<br>chain performance reports us-<br>ing SCIM data so that manage-<br>ment can monitor procurement<br>efficiency, inventory utilization,|High||To do|



63 

||and supplier performance<br>across the entire organization.<br>_Enterprise Supply Chain Per-_<br>_formance Report_|||
|---|---|---|---|
|EA - 2|As an Operations Manager, I<br>want the Business Intelligence<br>and Analytics System to display<br>real-time inventory status from<br>the SCIM module on the enter-<br>prise dashboard so that deci-<br>sion makers have an accurate<br>and up-to-date view of organi-<br>zational resource availability.<br>_Enterprise Inventory Status_<br>_Dashboard_|High|To do|
|EA - 3|As a Finance Officer, I want the<br>Business Intelligence and Ana-<br>lytics System to generate pro-<br>curement cost analysis reports<br>using SCIM transaction data so<br>that budget utilization and pro-<br>curement spending patterns<br>can be monitored across all<br>agency departments.<br>Enterprise Procurement Cost<br>Analysis|Medium|To do|
||As an Operations Manager, I<br>want the Business Intelligence<br>and Analytics System to track<br>KPIs related to supply chain<br>operations such as order fulfill-|||
|EA - 4|ment rate, stock turnover, and<br>supplier delivery accuracy so<br>that organizational performance<br>can be measured consistently.<br>_Supply Chain KPI Tracking_|Medium|To do|
|EA - 5|As an Operations Manager, I<br>want the Business Intelligence<br>and Analytics System to gener-<br>ate predictive analytics reports<br>usinghistoricalSCIMdata so|Low|To do|



64 





|that the organization can antici-<br>pate inventory shortages and<br>procurement needs before they<br>occur.|
|---|
|_Predictive Supply Chain Analyt-_<br>_ics_.|



**Table 9.** 

### _Sprint Backlog_ 

|**User**<br>**Story**|**User Story**|**Task**|**Timeline**|**Responsibil-**<br>**it**|**Status**|
|---|---|---|---|---|---|
|**No.**||||**y**||
|||**Sprint 1**||||
||As a procurement of-<br>ficer, I want you to create|Designing|7hrs|Gerry Mae Joy<br>Ramoso||
||a digital purchase order<br>with supplier details and|Coding|7hr|Franie Joy Va-<br>liente||
|U - 041|item quantities. So<br>that I can officially re-<br>quest stock from ven-<br>dors.<br>_Create PO generation_<br>_form._|Document-<br>ing|5hrs<br>|Shan Cai<br>Conag,<br>Joella Gernale,<br>Zarah Jane<br>Sotto|Done|
||As an agency admin, I<br>want to review and digi-|Designing|4hrs|Gerry Mae Joy<br>Ramoso||
||tally approve or reject<br>pending purchase or-|Coding|5hrs|Franie Joy Va-<br>liente||
|U - 042|ders. So that we can<br>control budget and in-<br>ventory expenditures.<br>_Create PO approval_<br>_workflow_|Document-<br>ing|3hrs<br>|Shan Cai<br>Conag,<br>Joella Gernale,<br>Zarah Jane<br>Sotto|Done|
||As an inventory man-<br>ager, I want the system|Designing|5hrs|Gerry Mae Joy<br>Ramoso||
|U - 045|to automatically update<br>inventory levels when a|Coding|5-6hrs|Franie Joy Va-<br>liente|Done|
||PO is scanned and re-<br>ceived. So that stock lev-<br>els are accurate in real-|Document-<br>ing|3hrs<br>|Shan Cai<br>Conag,<br>Joella Gernale,||



||time without manual data<br>entry.<br>_Create automated stock_<br>_update triggers._|||Zarah Jane<br>Sotto||
|---|---|---|---|---|---|
||As a procurement officer,<br>I want to track the real-|<br>Designing|6hrs|Gerry Mae Joy<br>Ramoso||
||time status of a PO (e.g.,<br>Pending, Shipped, Par-<br>|<br>Coding|8hrs|Franie Joy Va-<br>liente||
||tially Received, Com-|||||
|U - 046|<br>pleted). So that I have<br>visibility over the supply<br>chain pipeline.<br>_Create PO status track-_<br>_ing dashboard._|Document-<br>ing|4hrs|Shan Cai<br>Conag,<br>Joella Gernale,<br>Zarah Jane<br>Sotto|Done|
||As a warehouse re-<br>ceiver, I want the system|Designing|5hrs|Gerry Mae Joy<br>Ramoso||
||to automatically flag dis-<br>crepancies between or-<br>dered quantities and<br>|Coding|7hrs|Franie Joy Va-<br>liente||
|U - 047|scanned received quanti-<br>ties. So that I can easily<br>log damaged or missing<br>items.<br>_Create discrepancy log-_<br>_ging and alerting feature._|Document-<br>ing<br>**Sprint 2**|3hrs|Shan Cai<br>Conag,<br>Joella Gernale,<br>Zarah Jane<br>Sotto|Done|
||A  i l I|Designing|4hrs|Gerry Mae Joy<br>Ramoso||
||s an operatons ead,<br>want to generate auto-<br>|Coding|4-5hrs|Franie Joy Va-<br>liente||
|U - 058|mated delivery confirma-<br>tion emails to new hires<br>so that they know their<br>gear has arrived.|Document-<br>ing|4hrs|Shan Cai<br>Conag,<br>Joella Gernale,<br>Zarah Jane<br>Sotto|Done|
||As a manager, I want to|Designing|7hrs|Gerry Mae Joy<br>Ramoso||
|U - 059|<br>log delivery delays or<br>failed drop-offs so that|Coding|8hrs|Franie Joy Va-<br>liente|Done|
||we can change the can-<br>didate's start date.|Document-<br>ing|3hrs|Shan Cai<br>Conag,<br>Joella Gernale,||



66 

|Zarah Jane<br>Sotto|
|---|



### **Table 10.** 

### _Scrum Board_ 

|**User Story**<br>**No.**|**User Story**||**Status**||
|---|---|---|---|---|
|U - 041|As a procurement of-<br>ficer, I want you to create a<br>digital purchase order with<br>supplier details and item<br>quantities. So that I can offi-<br>cially request stock<br>from vendors.<br>_Create PO generation form._|||Done|
|U - 042|As an agency admin, I want<br>to review and digitally ap-<br>prove or reject pending pur-<br>chase orders. So that we<br>can control budget and in-<br>ventory expenditures.<br>_Create PO approval work-_<br>_flow_|||Done|
|U - 043|As a warehouse manager,<br>I want the system to auto-<br>matically generate unique<br>QR codes for each ap-<br>proved item in a PO. So<br>that items are prepped for<br>smart tracking before they<br>arrive.|To Do|||
||_Create QR code generator_<br>_linked to POs._||||
|U - 044|As a warehouse receiver,<br>I want to scan incoming<br>shipments using a QR<br>scanner to match them<br>against the open PO. So<br>that I can verify we received<br>exactly what was ordered.|To Do|||



67 

||_Create QR scanning & PO_<br>_verification logic._|||
|---|---|---|---|
|U - 045|As an inventory manager,<br>I want the system to auto-<br>matically update inventory<br>levels when a PO is<br>scanned and received. So<br>that stock levels are accu-<br>rate in real-time without<br>manual data entry.<br>_Create automated stock up-_<br>_date triggers._||Done|
|U - 046|As a procurement officer,<br>I want to track the real-time<br>status of a PO (e.g., Pend-<br>ing, Shipped, Partially Re-<br>ceived, Completed). So that<br>I have visibility over the<br>supply chain pipeline.<br>_Create PO status tracking_<br>_dashboard._||Done|
|U - 047|As a warehouse receiver,<br>I want the system to auto-<br>matically flag discrepancies<br>between ordered quantities<br>and scanned received<br>quantities. So that I can<br>easily log damaged or<br>missing items.<br>_Create discrepancy logging_<br>_and alerting feature._||Done|
|U - 048|As a smart warehouse sys-<br>tem, I want to suggest opti-<br>mal shelf locations for items<br>upon PO receipt based on<br>item category. So that the<br>put-away process is opti-<br>mized for the warehouse<br>staff.|To Do||
||_Create smart location_<br>_placement algorithm._|||



68 

|U - 049|As an agency auditor,<br>I want to export completed<br>purchase orders and their<br>receiving logs into PDF or<br>Excel formats. So that<br>we remain compliant with<br>reporting standards.<br>_Create data export fea-_<br>_ture for POs._|To Do|
|---|---|---|
|U - 050|As a procurement plan-<br>ner,I want to view an auto-<br>mated supplier perfor-<br>mance report based on PO<br>fulfillment times and accu-<br>racy. So that we can evalu-<br>ate vendor reliability over<br>time.<br>_Create vendor analytics_<br>_dashboard._|To Do|
|U - 051|As a Warehouse Manager, I<br>want to archive completed<br>documents so that inactive<br>records remain organized<br>but accessible for future ref-<br>erence.<br>_Document Archive Feature_|To Do|
||As a Procurement Officer, I<br>want every procurement<br>document to have a unique<br>tracking number so that<br>||
|U - 052|documents can be eas-<br>ily monitored throughout the<br>procurement process.<br>_Document Tracking Number_<br>_Generation Feature_|To Do|
|U - 053|As a Dispatch Rider, I want<br>to scan a document’s QR<br>code to quickly update its<br>transit status to “Out for De-<br>livery”.|To Do|
|U - 054|As an External Auditor, I<br>want to cross-reference|To Do|



69 

||a vehicle’s gate pass with<br>the exact QR inventory list<br>loaded onto that truck for<br>validation.|||
|---|---|---|---|
|U - 055|As a clerk, I want to log de-<br>livery failures or customs<br>delays so that internal<br>teams can adjust candidate<br>start dates.|To Do||
|U - 056|As a finance controller, I<br>want to upload and catego-<br>rize freight and shipping in-<br>voices so that true landed<br>costs are calculated.|To Do||
|U - 057|As a recruiter, I want to add<br>a tracking number to a lap-<br>top delivery so that I can<br>see when a new hire gets<br>their gear.|To Do||
|U - 058|As an operations lead, I<br>want to generate auto-<br>mated delivery confirmation<br>emails to new hires so that<br>they know their gear has ar-<br>rived.||Done|
|U - 059|As a manager, I want to log<br>delivery delays or failed<br>drop-offs so that we can<br>change the candidate's<br>start date.||Done|
||As a user, I want to preview<br>attached shipping PDFs di-|||
|U - 060|<br>rectly inside the system in-<br>terface so that I don't have<br>to download files locally.|To Do||



70 



<!-- Start of picture text -->
Day 1 Ideal<br>Day 2 Burndown<br>Day 3<br>Day 4<br>Day 5<br>Day 6<br>Day7<br>Day 8<br>Day 9<br>Day 10<br>Day 11<br>Day 12<br>Day 13<br>Day 14<br>196 182 168 154 140 126 112 98 84 70 56 42 28 14 O<br>Remaining Effort (hours)<br>Figure 4. Burndown Chart<br><!-- End of picture text -->

## **3.1.4 Toolstack** 

The development team adopted a set of tools to support project management, communication, diagramming, and documentation throughout the development of the Supply Chain and Inventory Management (SCIM) module. These tools were selected based on their suitability for the team's adapted Agile Scrum process and their ability to support collaboration among the SCIM development team and the overall ISMERS project. Table 11 presents the tools adopted by the development team and their respective purposes. 

**Table 11.** _Toolstack_ **<u>Category Tool(S) Adapted Purpose</u>** ~~a~~ 

71 

|Project Management|GitHub Project|Backlog Management, Sprint<br>Boards|
|---|---|---|
|Communication|Messenger,<br>Google Meet|Asynchronous team coordina-<br>tion, meetings, and Sprint Re-<br>views|
|Diagramming|draw.io|System diagrams and technical<br>models|
|Documentation|Microsoft Word|Project documentation and man-<br>uscript preparation|



## **3.2 Architectural Design Decisions** 

Architectural design decisions define the high-level structure of a system, its components, their relationships, and the principles governing its design and evolution. For this supply chain and inventory management system, these decisions were driven by the need for scalability, fault tolerance, and the ability to evolve individual modules independently without disrupting the entire platform. 

## **3.2.1 Why microservices? Justify the choice over monolithic ar-** 

## **chitecture** 

The decision to adopt a microservices architecture over a monolithic one reflects the complexity and modularity of modern supply chain operations. A monolithic architecture consolidates all functionality into a single deployable unit, which is straightforward to develop initially but increasingly diffi- 

72 

cult to scale and maintain as the system grows. Microservices instead decompose the application into independent, focused services that communicate through lightweight APIs. 



<!-- Start of picture text -->
Microservices Database<br>: Smart Warehousing System (SWS) >}<br>! Procurement<br>BQ ; Inventory Management System (IMS) seated)<br>Clients ——> API Gateway Lecce & SourcingPSM) Management aealal<br>ae Supplier/ Vendor Management (SVM) >]<br>: Purchase Order Management (POM) aaa<br>} Document Tracking & Logistics Records {<br>: System (DTRS) :<br>Figure 5. Microservice Diagram<br><!-- End of picture text -->

As illustrated in Figure 5, client requests enter through a single API Gateway, which routes them to six dedicated microservices: Smart Warehousing System (SWS), Inventory Management System (IMS), Procurement and Sourcing Management (PSM), Supplier/Vendor Management (SVM), Purchase Order Management (POM), and Document Tracking and Logistics Records System (DTRS). Each service is backed by its own isolated database. This structure supports the following advantages: 

73 

- Independent Scalability: Services like POM or IMS can be scaled independently during peak demand without over-provisioning the entire system. 

- Fault Isolation: A failure in one service, such as DTRS, does not cascade to others, ensuring continued availability across the platform. 

- Technological Agility: Individual services can be updated, replaced, or optimized without requiring full system rewrites. 

- Faster Deployment: Smaller, focused codebases allow for quicker testing, iteration, and release cycles. 

## **3.2.2 Core Architectural Patterns Used** 

The system is structured around three complementary patterns: Database-per-Service, API Gateway, and REST API. Each contributes to the overall modularity and maintainability of the architecture. 

- Database-per-Service Pattern: As also shown in Figure 5, each microservice maintains its own isolated database or schema. This prevents tight coupling at the data layer, meaning changes to one service's data model do not affect others, and each service can use the storage technology best suited to its needs. 

74 

- API Gateway Pattern: As shown in Figure 6, the API Gateway serves as the single-entry point for all client requests. Rather than clients communicating directly with individual microservices, the gateway handles five internal responsibilities before forwarding traffic: Request Routing, Authentication & Authorization (session-based with MFA/OTP), Load Balancing, Rate Limiting, and API Logging. This centralizes cross-cutting concerns and keeps each microservice focused solely on its business logic. 



<!-- Start of picture text -->
API Gateway<br>i Request Routing H<br>BR i Authentication & Authorization i<br>: Load Balancing :<br>q Rate Limiting i<br>4 API Logging i<br>Figure 6. AP/ Gateway<br><!-- End of picture text -->

- REST API Pattern: Helps establish standard interaction between frontend and backend. With the use of RESTful principles, the QR scanner and website will be able to communicate with the 

75 

server via standard HTTP protocols (GET, POST, PUT, DELETE). 

## **3.3 Development, Operations, and Quality Assurance (QA) Meth-** 

## **odology** 

This part will define the approach to software development and system maintenance, focusing on the collaboration of Dev and Ops teams for continuous delivery of high-quality software. 

## **3.3.1 DevOps Toolchain** 

The list below defines the tools that support the life cycle of the Supply Chain and Inventory Management system, from version control to automatic deployment. 

**Table 12.** 

_DevOps Toolchain_ 

|**Tool**|**Category**|**Project Implementa-**<br>**tion/ Purpose**<br>|**Roles/ Re-**<br>**sponsibilities**|
|---|---|---|---|
|HTML, CSS, Ja-<br>vaScript|Frontend|Development of re-<br>sponsive<br>UIs,<br>real-<br>time inventory dash-<br>board, and client-side<br>form validations.||



76 



|||Development of re-|
|---|---|---|
|PHP|Backend|sponsive<br>UIs,<br>real-<br>time inventory dash-<br>board, and client-side<br>form validations.|
|MySql|Database|Data management in<br>relational databases to<br>store user data, prod-<br>uct catalogs, stock in-<br>formation,<br>supplier<br>data,<br>and<br>transac-<br>tional information.|
|REST API|Communication<br>Protocol|<br>Secure<br>communica-<br>tion<br>between<br>PHP<br>backend and frontend<br>(or<br>third-party logis-<br>tics system)<br>through<br>JSON objects.|
|Session<br>Based Auth(MFA),<br>OTP|Security and Ac-<br>cess Control|<br>Role-based<br>access<br>control (RBAC) and<br>authentication for se-<br>cured<br>administrative<br>functions<br>and<br>OTP/MFA for high-se-<br>curity tasks.|
|Git / GitHub|Version Control|Code tracking, collab-<br>oration<br>on<br>feature<br>branches, and history<br>of codes|
|GitHub Actions|DevOps|CI/CD<br>pipelines<br>through automation for<br>testing, linting, and de-<br>ployment.|



77 



<!-- Start of picture text -->
Build Code Developmentt<br>> & ©<br>+h, +.9— ®& P<br>Developer System Code Source Control Pipeline Stage<br>| wel<br>Infrastructure Code Production<br>Figure 7. Infrastructure as a Code (laC)<br><!-- End of picture text -->

## **3.3.2 CI/CD Pipeline Design** 

The CI/CD pipeline automates quality checks and software delivery for the SCIM module. Given that the system is composed of multiple interconnected submodules, every code change must be tested and reviewed before it reaches agency users. This controlled workflow reduces deployment errors, improves software traceability, and supports the continuous improvement of SCIM across development cycles. As shown in Figure 9, the pipeline runs in four sequential stages where each stage must pass its quality checks before the next one begins. 

78 



<!-- Start of picture text -->
—————_—__—<br>i } TS2 Sto Actons PIPELINE ALERTING<br>=La!- CI ‘(Continuousator)Integration) alee— £E Pipeline"eenEnginelet—1 Build/ Deploy Fature ;<br>: wot | Fcode —> atest —> checrs, —> “StS<br>i cites : ii €0(Continuous Deployment) ?flee L4 Server jseme{ nostogetatom cus!<br>venesnnnsnsnasnesee!” {Deployment> S°23."#—™ Deployment —> Ls<br>Figure 9. Ci/CD Pipeline<br><!-- End of picture text -->

1. Commit Stage: Developers work on feature branches and submit changes through pull requests with clear, descriptive commit messages. This stage covers updates to the PHP backend, JavaScript frontend, REST APIs, QR scanner logic, database scripts, and authentication components. Pull requests trigger a team review where the affected module is flagged for testing. Any commit that fails to meet branch rules or introduces merge conflicts is rejected and returned to the developer for correction. This keeps the source code organized, traceable, and accountable throughout the development cycle. 

2. Build and Testing Stage: When a commit or pull request arrives, GitHub Actions sets up a PHP environment with the required dependencies and a test database. The pipeline checks syntax, dependencies, and code quality before running PHPUnit backend 

79 

tests covering inventory, procurement, and supplier functions. Integration tests then verify the interactions between the frontend, APIs, and database. QR scanning logic, authentication flows, role-based access, and input handling are also tested at this stage. Any failure triggers immediate feedback to the developer. Only code that passes all checks moves forward to Security Analysis. 

3. Security Analysis: This stage scans the application and its dependencies for security vulnerabilities. Given that SCIM handles sensitive data including inventory records, procurement transactions, supplier information, and user accounts, security checks are not optional. The pipeline scans PHP dependencies for known vulnerabilities, checks for exposed credentials, and reviews authentication flows, OTP systems, access control logic, input handling, and API permissions. Issues are categorized by severity. Critical vulnerabilities block deployment immediately while lower severity findings are logged for scheduled remediation. Security analysis happens inside the pipeline, not after deployment. 

4. Deployment Stage: Code that clears all previous stages is deployed first to a staging environment where connections, APIs, QR scanning, permissions, and core workflows are verified 

80 

across inventory, procurement, supplier, purchase order, and logistics functions. Once staging approval is confirmed, the code moves to production with database migrations and secure configurations applied. Every release is tagged to its exact commit for full traceability. Rollback options are available for critical failures such as stock update errors, authentication breakdowns, or API outages, keeping the pipeline stable and reliable throughout the system lifecycle. 

## **3.3.3 Testing Strategy** 

Testing strategy determines the multi-tiered testing approach adopted to ensure the functionality and security of the system. It involves: 

- Unit Testing: Testing of individual PHP and JS components separately. 

- Integration Testing: Checking the interaction between the QR Scanner and the *Inventory API. 

- Security Testing: Security testing of MFA and Session-based authentication for avoiding any unauthorized access. 

- User Acceptance Testing (UAT): Testing the ability of the staff of agency to track logistics and procurement data 

81 

## **3.4 Innovation Framework** 

The proposed SCIM module is built around four practical innovations that directly address the limitations of the existing ISMERS system. Each innovation reflects a deliberate design decision to improve how supply chain data is captured, managed, and acted upon. 

**QR-Driven Smart Warehousing.** Conventional stock movement recording relies on manual entry, which introduces delays and recording errors. SCIM implements QR code scanning at the point of transaction, allowing warehouse staff to record receipts, transfers, and withdrawals in real time without manual input. This reduces human error and keeps inventory data current throughout the day. 

**Integrated Supply Chain Architecture.** Previously, supply chain functions in ISMERS operated across separate modules with no unified flow. SCIM consolidates six functions — Smart Warehousing, Inventory Management, Procurement, Supplier Management, Purchase Order Management, and Delivery Tracking — into a single, interconnected module. This integration eliminates data silos and ensures that a transaction recorded in one function is immediately reflected across all related functions. 

**Demand-Responsive Inventory Management.** SCIM introduces 

threshold-based stock monitoring, where the system automatically triggers 

82 

reorder alerts when inventory levels fall below a defined minimum. This removes the need for periodic manual stock checks and ensures that procurement action is initiated before shortages occur. 

**Inventory Reporting and Analytics.** To support informed decisionmaking, SCIM provides real-time dashboards and summary reports covering stock levels, procurement activity, supplier performance, and delivery status. These reports draw directly from live transaction data, giving managers an accurate and up-to-date view of supply chain operations at any point in time. 

83 

# **REFERENCES** 

- Abd-Elwahab, A. M., Mohamed, A. G., & Shaaban, E. M. (2023). Micro- 

Services-driven enterprise architecture model for infrastructure optimization. _Future Business Journal,_ 9(1). https://doi.org/10.1186/s43093-023-00268-3 

- Alghamdi, H. (2024). Assessing the Impact of Enterprise architecture on Digital Transformation Success: A Global Perspective. _Sustainability,_ 16(20), 8865. https://doi.org/10.3390/su16208865 

- Amaro, R., Pereira, R., & Da Silva, M. M. (2024). Mapping DevOps capabilities to the software life cycle: A systematic literature review. _Information and Software Technology,_ 177, 107583. https://doi.org/10.1016/j.infsof.2024.107583 

- Anade, M. a. M., Calibo, C. T. C., Noveda, J. P., Yu, W. R., & Verecio, R. L. (2023). Leyte Normal University: Supply Inventory Management System. Zenodo (CERN European Organization for Nuclear Research). https://doi.org/10.5281/zenodo.10007939 

- Bajdor, P. (2024). Evaluating Current and future Impacts of cloud computing on enterprise operations: A Comparative analysis. _Procedia Computer Science,_ 246, 5185–5194. https://doi.org/10.1016/j.procs.2024.09.614 

84 

- Banerjee, P. (2024). System integration, from middleware to APIs _. International Journal of Computer Trends and Technology, 72_ (3), 37–45. https://doi.org/10.14445/22312803/ijctt-v72i3p106 

- Bautista, J. V., Jr., & Young, M. N. (2022). Effective inventory management system in efficient supply and distribution management in one of manufacturer of foods seasoning products in the Philippines. _In 2021 International Conference on Information Management, Innovation Management and Industrial Engineering (ICIII)._ IEEE. https://doi.org/10.1109/ICIII53469.2021.00033 

- International Organization for Standardization & International Electrotechnical Commission. (2023). ISO/IEC 25010:2023 Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model _. iso.org._ https://www.iso.org/standard/78176.html 

- Kubáňová, J., Kubasáková, I., Čulík, K., & Štítik, L. (2022). Implementation of barcode technology to logistics processes of a company. _Sustainability,_ 14(2), 790. https://doi.org/10.3390/su14020790 

- Liu, S., Liu, O., & Chen, J. (2023). A review on business analytics: definitions, techniques, applications and challenges _. Mathematics,_ 11(4), 899. https://doi.org/10.3390/math11040899 

85 

- Llabres, E. G. (2023). Auto Parts Inventory Management System. _International Journal of Scientific and Management Research,_ 06(09), 314– 329. https://doi.org/10.37502/ijsmr.2023.6922 

- Lee, R. (2021). The Effect of Supply Chain Management Strategy on Operational and Financial Performance. _Sustainability,_ 13(9), 5138. https://doi.org/10.3390/su13095138 

- Pabustan, R. (2025). Examining the functionalities of OPIS on the procurement operation of HEI in the Philippines _. International Journal on Culture History and Religion, 7(SI2),_ 803– 825. https://doi.org/10.63931/ijchr.v7isi2.92 

- Pabustan, R. S., & Concepcion, A. T. V. (2026). Streamlining the Procurement Lifecycle: An Integrated Web-Based Platform for PPMP Consolidation and Document Tracking. _International Journal of Multidisciplinary Applied Business and Education Research,_ 7(5), 2061– 2074. https://doi.org/10.11594/ijmaber.07.05.16 

- Republic Act No. 10173. (2012). Data Privacy Act of 2012. _Official Gazette of the Republic of the Philippines._ https://www.officialgazette.gov.ph/2012/08/15/republic-act-no-10173/ 

86 

- Schwaber, K., & Sutherland, J. (2020). The Scrum Guide: The definitive guide to Scrum: The rules of the game. _Scrum Guides._ https://scrumguides.org/scrum-guide.html 

- Tao, S., Liu, S., Zhou, H., & Mao, X. (2024). Research on Inventory Sustainable Development Strategy for Maximizing Cost-Effectiveness in Supply Chain. _Sustainability,_ 16(11), 4442. https://doi.org/10.3390/su16114442 

- The Open Group. (2022). The TOGAF® standard — Introduction and core concepts (10th ed.). _The Open Group._ https://digital-portfolio.opengroup.org/togaf-standard/main/home-page.html 

- National Institute of Standards and Technology. (2024). The NIST cyber- 

security framework (CSF) 2.0 (NIST Cybersecurity White Paper 29). _U.S. Department of Commerce._ https://doi.org/10.6028/NIST.CSWP.29 

- Vaičiūtė, K., & Katinienė, A. (2025). Improving the information systems of a warehouse as a critical component of logistics: the case of Lithuanian logistics companies. _Systems,_ 13(3), 186. https://doi.org/10.3390/systems13030186 

- Yaqin, M. A., Ariyanto, S. A., Amtini, L. S., & Zhalianti, F. N. (2024). Development of a QR Code-Based Inventory System and Consumable 

87 

Material Management using Django Python. _Journal of Intelligent Computing & Health Informatics,_ 5(2), 64. https://doi.org/10.26714/jichi.v5i2.15578 

88 

# **Appendix A: DETAILED TECHNICAL DOCUMENTATION** 

## **A.1 System Architecture** 



<!-- Start of picture text -->
‘Wes eROWSER |<br>[— | DATABASEPom<br><!-- End of picture text -->

89 

# **Appendix B: Project Management Artifacts** 

## **B.4 Gantt Chart or Project Timeline** 



<!-- Start of picture text -->
TASKNo. M T W TH FRI SAT SUN<br>(U}al POM Ui/OTRSUL<br>U-2 POM Ua/ DTRSU2<br>U-3 Pomus<br>U-4 Pomua<br>U-5 POM US<br>U-6<br>U-7<br>U-8<br>U-9<br>U-10<br><!-- End of picture text -->



<!-- Start of picture text -->
ACTIVITY JUNE JULY AUGUST SEPTEMBER OCTOBER<br>MTWTHFRISATSUN MTWTMFRISATSUN «MT WTHFRISATSUN = AMTWTHFRISATSUN ——_MTWTHFRISATSUN<br>PLANNING<br>DESIGNING<br>DOCUMENTING<br>CODING<br>TESTING<br>DEPLOYMENT<br><!-- End of picture text -->

90 

# **Appendix H: Technical Adviser Curriculum Vitae** 



<!-- Start of picture text -->
@B Bik 20 Lot 8, Calamansian St, Capitol Park, Caloocan City, 1400<br>& December9,1993<br>KR 0955 759 0045<br>Dren090909@gmail.com<br>PROFILE<br>‘A passionate and dedicated IT professional seeking an opportunity to contribute my technical expertise, teaching<br>experience, and problem-solving skills in a dynamic organization. Eager to inspire learners, embrace new<br>challenges, and drive innovation while continuously growing both professionally and personally<br>EDUCATION<br>04.2025 - Present First City Providential College<br>Master of Information Technology (MIT)<br><!-- End of picture text -->



<!-- Start of picture text -->
07.2019<br>- 07.2021 BestlinkCertificationCollegein Professional ofthe PhilippinesEducation<br>062014-05.2017 Bestlink College ofthe Philippines<br>EXPERIENCE<br>(08.2024 - present CollegeBestlink LTCollegeInstructorof the Philippines<br>(02.2023- 04,2024 Zapport Services ine.<br>02.2021- 072021 ITStait<br>PCEXPRESS<br>Management Trainee<br>06.2019-03.2020 Bestlink College of the Philippines<br>Instructor<br>fon asaen College LT<br>aad2017-04. St.FacultyDominicTeacher Institute — Fairview<br>ee Sonshine Media Network International<br>selenite asc’ VideoEditor& Social Media Staff<br>SKILLS<br>Y Computer literacy and familiarity with graphics software<br>V To be thorough and pay attention to detail.<br>Y The ability to work well with others<br>Y Knowledge of media production and communication.<br>V Tobe flexible and open to change.<br>SOFTWARE SKILLS<br>Y Microsoft Office<br>Y Adobe Photoshop<br>V Adobe Premiere<br>Y Capeut<br>Y Canva<br><!-- End of picture text -->



<!-- Start of picture text -->
PERSONALITY<br>Communicative Punctuality<br>Creativity Organized<br>CERTIFICATIONS<br>10" SIMP ~ AAIR ~ BCP Multidisciplinary Research Festival Bestlink College of the Philippines<br>Committee Member March 10, 11, 12, and 13, 2026<br>3" BSOA and BSAIS Research Exposition 2026 Bestlink College ofthe Philippines<br>‘Committee Chairperson January 9, 2026<br>Research Forum 2025 and Research Seminar 2025 Bestlink College of the Philippines<br>Committee Member July 13,20,27. andAugust3, 10,2025<br>Research Seminar 2025 about Publication and 9° MRF Bestlink College of the Philippines<br><!-- End of picture text -->



<!-- Start of picture text -->
Resource Speaker July 20, 27 and August 3, 10, 2025<br>REFERENCES<br>Jordan Cabading Cyndy P. Vietor<br>LT Instructor OLFU Accounting Staff at Oriental Tin Can & Metal Sheet MFG.<br>(0948 476 8089 (0950 173 1467<br>Jordancabading@gmail.com 425.eyndypegares@gmail.com<br>AldrenhoSevillaA6Mamatus<br>Name&Signature<br><!-- End of picture text -->

91 

92 

# **Appendix I: Research Adviser Curriculum Vitae** 



<!-- Start of picture text -->
RONALD G. ROLDAN JR<br>INFORMATION TECHNOLOGY<br>PROFILE<br>CONTACT To obtain a position in a growth-oriented organization where I can utilize<br>a7 my expertise in IT project management, system development, and research<br>5050576572726) advising to lead projects, deliver high-quality outputs on time, and contribute<br>4= Ronaldroldan101@gmail.com" to the organization's efficiency and innovation.<br><!-- End of picture text -->



<!-- Start of picture text -->
Q 16 Esmeralda St. Brey<br>Tandang Sora QC WORK EXPERIENCE<br>BESTLINK COLLEGE OF THE PHILIPPINES — 9019-2025<br>IT INSTRUCTOR<br>EDUCATION<br>BESTLINK COLLEGE OF THE PHILIPPINES 2023- 2025<br>An = 208) BSIT Research Coordinator<br>BESTLINK COLLEGE OF THE PHL.<br>+ Bachelorof Science in BESTLINK COLLEGE OF THE PHILIPPINES 2019-2025<br>Information Technology BSIT Research Adviser<br>SS SEER! * Advised and presented research papers locally and<br>internationally (Kuala Lumpur, Malaysia)<br>* Certificate of Professional<br>Education * Developed and managed multiple IT Capstone and ERP<br>sts Dapeng projects (HRIS, Financial, Freight, and Hospital Management<br>POLYTECHNIC UNIVERSITY OF THE Systems)<br>PHL.<br>+ Master of Information Technology * Delivered resource speaking engagements on BSIT research<br>( Sunits) agenda and project development<br>SKILLS * Module developer and panelist for IT capstone defenses<br>+ Web Development (HTML, CSS,<br>JavaScript, PHP) KEY PROJECTS AND SUPERVISED<br>* Programming8 e ( (C, Java, §C++) aa "Ta Lela nieee<br>* Freight Management System<br>* Financial Management System<br>eee aes i<br>el Hariwareand Newer * School and Hospital Management Systems<br>Troubleshooting * Airport Management System<br>+ Scrum Master and Agile Practices + HRIS and Payroll Management Systems<br>+ Project Management & Leadership * Transport Network Vehicle System<br><!-- End of picture text -->



<!-- Start of picture text -->
PERSONAL INFORMATION<br>Age: 28<br>Dos: February 3, 1997<br>Nationality: Filipino<br>Religion: Christian<br>Civil Status: Single<br>Height: 5'5”<br>Weight: 65 kg<br>CERTIFICATIONS AND TRAININGS<br>+ AGILE DEVELOPMENT METHODOLOGY (2018)<br><!-- End of picture text -->



<!-- Start of picture text -->
+ INFORMATION TECHNOLOGY IN MIXED REALITY (2018)<br>+ FACULTY IN-SERVICE TRAININGS (2020, 2022, 2023, 2024)<br>+ IN-SERVICE TRAINING FOR TEACHERS (INSET)<br>»* FACULTY RESEARCH SEMINARS<br>TEACHING EXPERIENCE<br>* COMPUTER PROGRAMMING 1<br>»* WEB DEVELOPMENT 1 & 2<br>* SYSTEM INTEGRATION AND ARCHITECTURE<br>* BUSINESS PROCESS MANAGEMENT<br>* NETWORKING 1, ITSP2 WEB SECURITY<br>* DATABASE MANAGEMENT SYSTEM 1<br>* INFORMATION MANAGEMENT<br>* CAPSTONE PROJECT AND RESEARCH1 & 2<br>CHARACTER REFERENCES<br>MS. JESSICA BENARES MR. JORGE B. LUCERO<br>RMS - TEACHER IT PROFESSOR,<br>& 09168229335 BESTLINK COLLEGE OF THE PHILIPPINES<br>& 09460669897<br><!-- End of picture text -->

93 

