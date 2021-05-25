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

# RADIUS
## How it works
* Clients send the server a RADIUS authentication request. The client always decides what is included in the request, not the server. Client is 100% responsible for everything in the request. 

## Authorize Steps
* RADIUS server looks at the request and asks, "Can I even deal with this request?" The answer depends on the type of authentication types enabled in the server, what the server can look up in a database, and what is included in the request. 
* Server then starts querying the modules in the authorize section. "Hey Unix module, can you handle this one?" "Hey Pap module, can you handle this one?" "Yo Mschap module, how about you?"
* Eventually one of the modules will respond, "Yup, I see something in the request I recognize. I can actually do something!" The module does this by looking in the request for key attributes, such as MS-CHAP-Challenge (for mschap), or CHAP-Challenge (for chap), or EAP-Message (for eap). Or it may just assume it needs to add something to every request.
* If the module thinks it can authenticate it fires back, "I can't authenticate this user now (I was just told to authorize them), but my pal in the Authenticate section can! Hey, set the Auth-Type to me!"
* If the module doesn't see anything it recognizes, or knows it doesn't need to lookup anything, it doesn't do anything.

## Authenticate Steps
* After authorize is done, the server checks to see if anything set the Auth-type. If nothing did, it rejects the request. 
* If a client sends a request with a User-Password attribute (and let's say Pap is enabled and set to Auth-type = pap) then in authenticate, the server calls the pap module again: "I see a User-Password, which is what the user entered. That's nice, but I need to compare it with something. Ah! Another module added the "known good" password for this user in authorize!"
* So what is happening here? The server is comparing the local "known good" password to the password provided by the client (user). This is basically how authentication works. 
* The "known good" password comes from another module and the pap module just handles PAP authentication. Why? This way the "known good" password can come from the users file, SQL, LDAP, /etc/passwd, external program, etc. pretty much anywhere!
* If the LDAP module was listed in authorize it will run and check, "Can I find a "known good" password for this user?" If yes, then it adds the "known good" password to the request so another module in authenticate can use it. 
* Keep in mind MS-CHAP module looks for either a clear text password or nt-hash and if one hasn't been added by a datastore the MS-CHAP module can't authenticate the user because it does not have the info it needs to validate MS-CHAP. Why does this matter? Because the MS-CHAP data in the request might be right, but the server needs a way to know this. If it can't then it will reply with a reject. 


### Resources:
* https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/
* https://wiki.freeradius.org/guide/Concepts