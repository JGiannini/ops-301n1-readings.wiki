# Web Server Deployment
## What is NGINX?
* Open source (free to the public to use and contribute to) web service for reverse proxying, HTTP caching, load balancing, media streaming. 
* Can also serve as a proxy server for email and a reverse proxy and load balancer for HTTP, TCP, and UDP servers. 

## History
* Created by Igor Sysoev to handle the C10K problem, whcih was an issue with web servers having a hard time handling a large amount of simultaneous connections. 
* Genius was in the event-driven, asynch architecture that allowed servers to operate high performing contexts and become super fast. 
* Today it is used to power hundreds of thousands of simultaneous connections and more than 400 million web sites. 
* Now used by companies like Netflix, Dropbox, and Zynga

## Web Server
* NGINX beats Apache when it comes to benchmarking tests for performance. 
* Supports modern web components like WebSocket, HTTP/2, gRPC and streaming formats.

## More than Web Serving
* Commonly used as a reverse proxy and load balancer because it can handle a high volume of connections
* Also commonly used between clients and a second web server as an SSL/TLS terminator or web accelerator
* NGINX can handle the things that slow down sites usually, like negotiating SSL/TLS or compressing and caching content for better performance. 
* Dynamic sites ysing technologies like Node.js and PHP frequently use NGINX as a content cache and reverse proxy to load on application servers.

Resource: https://www.nginx.com/resources/glossary/nginx/
