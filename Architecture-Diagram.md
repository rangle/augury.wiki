```
+-----------------------------------------+     +---------------------------------------------+     +-------------------------------------+
|                                         |     |                                             |     |                                     |
|  Inspected Application (IA)             |     |  Middleware (MW)                            |     |  Front-End (FE)                     |
|                                         |     |                                             |     |                                     |
+-----------------------------------------+     +---------------------------------------------+     +-------------------------------------+
|                                         |     |                                             |     |                                     |
|  +-----------------------------------+  |     |  +-----------------+   +-----------------+  |     |  Dev Tools Page                     |
|  |                                   |  |     |  |                 |   |                 |  |     |                                     |
|  |  Back-End (BE)                    |  |     |  |  Content        |   |  Background     |  |     |  - Angular 2 application            |
|  |                                   |  |     |  |  Script (CS)    |   |  Script (BS)    |  |     |                                     |
|  +-----------------------------------+  |     |  |                 |   |                 |  |     |  - Flux style architecture          |
|  |                                   |  |     |  |                 |   |                 |  |     |                                     |
|  |  * Listens to changes on DOM  <-----------------+             +------->               |  |     |  - Emits UserActions                |
|  |                                   |  |     |  |                 |   |                 |  |     |                                     |
|  |  * Sends data through MW      +----------------->             <-------+               |  |     |  - Listens to BE & FE Actions       |
|  |                                   |  |     |  |      +          |   |       ^  +      |  |     |                                     |
|  |                 ^                 |  |     |  +------|----------+   +-------|--|------+  |     |                                     |
|  +-----------------|-----------------+  |     |         |                      |  |         |     |                                     |
|                    |                    |     |         |                      |  +-----------------> * BE Action                       |
|                    +--------------------+-----+---------+                      |            |     |                                     |
|                      CS injects the BE  |     |                                +--------------------+ * User(FE) Action                 |
|                      into the IA        |     |                                             |     |                                     |
|                                         |     |                                             |     |                                     |
+-----------------------------------------+     +---------------------------------------------+     +-------------------------------------+

Communication between BE & CS is done using the            Communication between CS & BS is done using the chrome.runtime.onConnect,  
window.postMessage and window.onMessage APIs               chrome.runtime.sendMessage and chrome.runtime.onMessage APIs               
```