# What is Group Policy (GPO) and What Role Does It Play in Data Security?
## What is it?
* Group Policy provides admins a tool to manage and configure operating systems, applications and users’ settings. 
* Group Policies also let admins increase the security of user’s computers and help defend against inside and external attacks.

## Group Policy Object
* A Group Policy Object (GPO) is a group of settings that are created using the Microsoft Management Console (MMC) Group Policy Editor
* Admins can associate GPOs with a single or many Active Directory containers, which includes things like sites, domains, or organizational units (OUs). 
* Using the MMC, admins can create GPOs that define registry-based policies, security options, software installation, etc.
* Active Directory applies GPOs in this order: local policies -> site policies -> domain policies -> OU policies.

## Why use it?
* Group Policy helps admins secure data and core IT infrastructure...very important needs!
* Windows by default also includes a number of security holes, which can be patched up using GPOs
* Example: what if we wanted to implement a policy of least privilege where users only have the permissions they require to do their job? We'd use a GPO to disable Local Administrator rights globally in the network and grant admin privileges to individuals or groups based on their roles.

## Benefits
* Password Policy - Enforce password requirements like password length, complexity, and rotation. 
* Systems Management - Save time and cut down on the mundane, e.g. apply a standardized, universal GPO vs. configuring individual user accounts
* Health Checking - Make sure we have a healthy environment that is up to date and protected from the latest security threats by deploying software updates and system patches across our domain

## Limitations
* It helps to know PowerShell. The GPO editor itself is dense and can take time to wade through menus and submenus. 
* GPO updates occurs every 90 to 120 minutes. We can edit this, but be careful because constant updates can impact network traffic
* Group Policy auditing and monitoring is needed because a bad attacker can gain access and move laterally across a network without detection

Source: https://www.lepide.com/blog/what-is-group-policy-gpo-and-what-role-does-it-play-in-data-security/
