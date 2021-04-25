# Active Directory

## What is it?
* Microsoft's directory and identity management service for Windows domain networks. Also used by Exchange Server and SharePoint Server plus third party applications.  
* First introduced in Windows 2000 and comes with Windows Server operating systems.

## What is it made up of?
* Active Directory Domain Services (AD DS): this is the core service used to manage users and resources
* Active Directory Lightweight Directory Services (AD LDS): low-overhead version of AD DS
* Active Directory Certificate Services (AD CS): Issuing and managing digital security certificates
* Active Directory Federation Services: sharing identity and access management information across organizations and enterprises
* Active Directory Rights Management Services (AD RMS): information rights management, a.k.a. controls user access to stuff like documents, workbooks, presentations, etc. 

## Features
* Schema: defines the classes of objects and attributes contained in the directory, ex: User, Group, Contact, Computer, Shared Folder, Printer, and Organizational Unit + descriptions for each one
* Global catalog: contains detailed info about every object in the directory
* Query and index mechanism: allows users, admins, and apps to find the info they need
* Replication service: communicates directory data across the network
* Authentication: Via Kerberos

## Active Directory Domain Services Overview
* AD DS is the primary Active Directory service. We use it to authenticate users and control access to network resources
* The server running AD DS is called a domain controller. Most Windows domain networks have at least 2 domain controllers, a primary and a backup. 
* When a user logs in, they authenticate to a domain controller and receive access to specific resources based on pre-defined admin policies

## Active Directory Data Structures
* AD stores info about network users like names, phone numbers, passwords and resources (servers, storage volumes, printers, etc.). This information is all stored in a hierarchical structure that consists of:
    * Domain: Collection of objects (users, devices) that all share the same AD database. The domain is identified by a DNS name like example.com
    * Tree: Collections of one or more domains with contiguous naming (they have the same root name like marketing.example.com, sales.example.com, etc.). 
    * Forest: Collection of one or more trees that share a common schema, global catalog, and directory configuration, but are not part of a contiguous namespace. The forest is usually the security boundary for an enterprise network. 

* We group objects inside a domain into organizational units (OUs) to help make administration and policy management easier. Why? Admins can create OUs to mirror functional, geographical, or business structures and then apply OUs to them. So it makes it easier to delegate control. 

## Benefits
* Security: Controls access to network resources
* Extensibility: easy to organize AD data to align with their org structure and any business needs
* Simplicity: admins can manage user IDs and access across an entire company from one place, which saves time and $$
* Resiliency: AD supports redundant components and data replication to create high availability and continuity. 

## Azure Active Directory
* Azure AD is Microsoft's next-gen, cloud-based identity management solution that controls access to SaaS like Mircosoft 365 (Office 365), internally developed cloud apps running on Azure, and other enterprise apps. 
* Azure adds support for things like: just-in-time access control, MFA, passwordless technologies, native mobile device management, and identity federation standards like SAML tokens and OAuth. 

  

