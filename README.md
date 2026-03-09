# MileStone6
This week I added the full Admin Networking Subsystem to my StoreFront project. The goal for this milestone was to design how the admin side of the program communicates with the StoreFront using a background server thread, and to update all diagrams and code structure to support that.

What I Added This Week
Admin Classes
I created the main classes that will handle admin communication:

AdministrationApp – the admin menu the instructor will run

AdministrationService – sends commands (R and U) to the server

AdminServerThread – runs the admin server in the background

AdminNetworkServer – listens on port 6666

AdminCommandHandler – processes commands and talks to InventoryManager

AdminInvalidException / AdminServiceException – custom exceptions

These are skeletons only right now (no full logic yet), which is exactly what this milestone required.

Updates to Existing Classes
StoreFront
Added an adminServerThread field

Added startAdminServer(int port, InventoryManager manager)

This lets the admin server run in parallel with the game user

InventoryManager
Added updateInventory(List<SalableProduct>)

Added getAllProducts()

These are used by the admin commands

UML and Flowchart
UML
I updated my UML to include all new admin classes and the connections between them.
The diagram now shows:

Admin client → Admin service → Admin server

Admin server → Command handler → InventoryManager

StoreFront starting the admin server thread

Flowchart
I rebuilt my flowchart with three swimlanes:

Game User (StoreFront)

Admin (AdministrationApp)

Admin Server (background thread)

This shows how the admin system runs at the same time as the game user and how commands flow through the system.

Admin Protocol
The admin system uses two simple commands:

Retrieve Inventory (R)
Admin sends: R

Server responds with JSON list of products

Update Inventory (U)
Admin sends: U + JSON payload

Server updates inventory and sends back confirmation

These commands will be fully implemented in the next milestone.

What’s Working Right Now
All new classes compile

Exceptions are in their own files

UML and flowchart match the code

StoreFront can start the admin server thread

The structure is ready for full networking logic next week****
