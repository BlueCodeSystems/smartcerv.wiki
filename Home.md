# Welcome to the SmartCerv Wiki!

![SmartCerv Logo](C:\Users\Tobsmak\Documents\BlueCode\Project Documents\SmartCerv\Phase 4 - deployment\cervical_icon.jpg)
## Background
In Zambia, the Cervical Cancer incidence rate (58 per 100, 000) is the 4th highest in the world. On top of that, the country’s HIV-prevalence rates are among the highest in the world with 12.3 percent of adults between the ages of 15-59, living with the virus. Researchers have also found that HIV positive women may be over times more likely to develop cervical cancer because of their compromised immune system. 

As a result, **PEPFAR** through the **United States Department of Defense (DOD)** and with support from the **Pink Ribbon Red Ribbon (PRRR)** provided a grant to **Project Concern International (PCI)** to support the **Government of The Republic of Zambia** to develop a national cervical cancer electronic system that has now come to be known as “SmartCerv”. Through the grant, PCI contracted a Zambian software development firm, **BlueCode Systems Limited**; to design, develop and deploy the solution.

SmartCerv is an electronic system used for the direct collection, secure storage and aggregate reporting of information emanating out of Cervical Cancer screening. SmartCerv can be installed on a computer, smartphone or tablet. 

## Why SmartCerv?
The goal of SmartCerv is to;
1. Assist Cervical Cancer screening service providers with an efficient way of capturing Cervical Cancer patient-level data to track clients at facility level and across the Cervical Cancer Prevention cascade.
2. Provide reports and visualizations for timely, consistent, complete, accurate and reliable reporting to support information-based decision making.
3. Enable information sharing among caregivers, information officers as well as decision makers across all levels.

## SmartCerv Capabilities
SmartCerv is offline-capable, meaning it does not need continuous internet connectivity – making it a perfect tool for facilities in low resource environments with connectivity problems such as Zambia. Additionally, SmartCerv has, among others, the following features;
* Capability to track clients that go to the health facility for cervical cancer screening.
* Enables collection of Cervical Cancer patient-level screening diagnostic, referral and treatment data.
* Capability to produce patient and aggregate information required for reporting, program planning and management decision-making.
* Capability to interoperate with other existing eHealth systems like SmartCare, DHIS2 (HMIS), eLMIS
* Capability to produce easy-to-use, customizable and intuitive data visualizations

## Deployment Status
SmartCerv has so far been deployed at 86 Cervical Cancer Screening centers across the country – spanning all the 10 provinces and Health providers designated to offer this service in the health facilities, have undergone effective training. 
SmartCerv was officially launched on 8th August, 2019 by the **Ministry of Health Permanent Secretary (PS)** - in charge of technical services, **Dr. Kennedy Malama** when he officiated at the 2019 two - day National Cancer and Palliative Care Conference, which was held at the National Institute of Public Administration (NIPA) Conference Hall, in Lusaka, Zambia.

# SmartCerv Architecture
![SmartCerv Architecture](C:\Users\Tobsmak\Documents\BlueCode\Project Documents\SmartCerv\Phase 4 - deployment\Picture1.jpg)

## Technology
SmartCerv is an open source distributed system based on a Client-Server architecture. The client consists of an android application and the server consists of a group of microservices. OpenMRS is an open source medical records system that is part of the server side architecture. The Android client application is designed to be used at facility level. The server side is used as a logical central store and processing unit for patient information. Data transmission is encrypted on both ends (Client and Server). Integrated with open source visualization and reporting platforms.

## Components
**Android client application** - An android application used by providers to record patient observations
**OpenMRS** - Medical record system used as a primary store for patient information and user management
**Middleware** - A group of microservices used to process requests from the client application to OpenMRS
**Superset** - Data visualization platform, will produce charts
**DHIS2** - Reporting platform with automated data ingestion



