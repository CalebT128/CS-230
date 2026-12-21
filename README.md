Summary of The Gaming Room and their requirements

The client was The Gaming Room. They have a game called Draw It or Lose It where teams attempt to guess an image as it is gradually revealed. They would like this to be available both on the web and on other platforms (and not just Android). I joined Creative Technology Solutions (CTS) and therefore needed to create a solution for this. The main constraints for this were that a player, team and game all must be unique, there can only be one instance of the game service in memory and the solution must also work over the web.

What did I do particularly well?

I believe that linking the design to the problems facing the client was done particularly well. Instead of focusing on the code itself I identified problems such as losing data when the program is restarted and the singleton not working across multiple servers. I also ensured that the document was written in such a way that a client could understand it.

How did the design aid the implementation of the code?

By writing a design first, it made implementing the code easier. Having identified the Entity class, the singleton GameService and the implementation for the unique name implementation I was aware of what I was creating before I started to implement the code. I also found the UML aided in understanding the relationship between Player, Team and Game.

What would I change about the design?

I would change the System Architecture view. I left this largely blank because it wasn't needed. However I would include a basic diagram showing the relationship between the database, app servers, load balancer and the clients. This would aid in visualising the distributed system.

How did I interpret the clients needs and why is this important?

The clients need is to have the game available across many devices with no advantage given to any team. Therefore I separated the business logic from the user interface and moved the game clock to the server. I also included security as this was important to the client. Interpreting the clients needs is important because it is possible to create a system that meets all the needs but may not address the clients needs.

How did I design my system? What would I do differently for this type of project?

I began by looking at the requirements, then at the constraints before selecting the appropriate design patterns. I would follow this for this type of project also. I would also look at the platforms upfront (as I have done in my Evaluation table), look at storage and scaling at the beginning and create a design before implementing the code.
