
* Statelessness means leaving data in the place where it most
logically belongs, and only in that place.  

* Most bugs are caused by disagreements about state (implicit coupling)

* Statelessness is a core value at bivio:

* Databases are normalized to ensure integrity

* Servers do trust client state (security) nor is it stored (scalability)

* Once and Only Once normalizes code

* Tests specify what the customer expects

* Code defines how the application behaves (not documentation)

* State is named, accessed explicitly (and if possible "provided")

* Configuration is checked-in and reused (RPM, perl)

* The source is in the repository (CVS)

* Releases are on the build server (RPM)

* This presentation is only stored on this server
