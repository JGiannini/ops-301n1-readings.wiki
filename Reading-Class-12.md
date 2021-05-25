# Computer Network | AAA (Authentication, Authorization and Accounting
## AAA
* Not roadside assistance, but a framework that is used to control who is allowed to use network resources via authentication, what they're authorized to do, and capture the actions performed while accessing the network.
* Authentication: Credentialed access. Common methods are to put authentication process on console port, AUX port. Admins can control who can access the network.
* Authorization: Enforces use policies on network resources AFTER a user has gained access to the network through authentication. So it is used to determine which resources a user is allowed to access and what specific level of operations can be performed. 
* Accounting: How admins can monitor and capture any actions performed by users while accessing network resources. This includes monitoring how long a user has access to a network. 

## AAA Implementation
* Implemented via using a local database of a device or by using an external ACS server. 
* Local database: If we need to use the local running config of our router or switch we should create users first for authentication and then assign privilege levels to the user for authorization. 
* ACS server: External ACS server is used for AAA whenever we need to configure both a router and ACS. This step includes creating a user, separate customized method list for authentication, authorization and accounting. Client or NAS (Network Access Server) sends authentication request to ACS server and the server makes the decision to allow the user to access the network resource or not via the credentials provided by the user. 
     * If the ACS server fails to authenticate the user, admins should use the local database of the device as backup (in the method list) to implement AAA. 

### Resources:
* https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/