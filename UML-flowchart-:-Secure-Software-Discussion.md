For this discussion, I have chosen to use Visual Paradigm as my open-source UML tool due to its comprehensive feature set and user-friendly interface, which supports a wide range of diagram types essential for modelling software behaviour and structure.

The OWASP weakness I have selected is A03:2021 ( Injection ). This category, which includes SQL, OS, and LDAP injection, is a perennial critical risk. An injection flaw occurs when untrusted data is sent to an interpreter as part of a command or query, tricking the interpreter into executing unintended commands or accessing unauthorized data.

The primary cause is a failure to properly separate data from commands. 

To model this, a UML Activity Diagram is the most appropriate choice for creating a flowchart. It effectively visualises the control flow and the decisions that lead to the vulnerable state. The diagram would illustrate the steps where user input is received, concatenated directly into a query without validation, and then passed to a database interpreter, resulting in a potential security breach.

The activity diagram below outlines the typical flawed process:

activity diagram

<img width="126" height="733" alt="image" src="https://github.com/user-attachments/assets/d3118660-68a2-48a7-8d04-01cf83ec548c" />

Upload the Activity diagram from the below link :

https://www.my-course.co.uk/pluginfile.php/1472535/mod_forum/post/648671/Discussion%20Unit%201%20-%20Activity%20Diagram.vpd


For presenting the design of a proposed secure software solution, I would use a combination of three UML models:

Use Case Diagram: This is appropriate for capturing the high-level functional requirements from a user's perspective. It would clearly show actors (e.g., User, Admin) and their interactions with the system (e.g., Login, SearchProduct). This helps establish the security perimeter and identify all entry points where untrusted data could enter the system, which is crucial for threat modelling.
Sequence Diagram: This model is ideal for detailing the dynamic interactions between objects in a specific scenario, such as a user login. It would explicitly show the message sequence between the user interface, controller, and the database. Crucially, it can visually contrast the vulnerable flow (e.g., directly passing user input to a query executor) with the secure flow (e.g., passing input to a parameterised query object), making the security control point clear and unambiguous for developers.
Component Diagram: This is highly appropriate for illustrating the high-level, modular structure of the system and its dependencies. It can show critical security components like an Input Validation Library, an Encryption Module, or a Database Access Layer as separate, reusable entities. This emphasises a secure, modular architecture where security controls are baked into the design rather than bolted on.
In summary, while an Activity Diagram perfectly models the flaw, a combination of Use Case, Sequence, and Component Diagrams provides a holistic and multi-faceted blueprint for designing secure software, addressing user requirements, detailed object interactions, and architectural integrity.



References

OWASP Foundation (2021) OWASP Top Ten. Available from: https://owasp.org/www-project-top-ten/ [Accessed 24 October 2025].

Visual Paradigm (n.d.) What is Unified Modeling Language? Available from: https://www.visual-paradigm.com/guide/uml-unified-modeling-language/what-is-uml/ [Accessed 24 October 2025].