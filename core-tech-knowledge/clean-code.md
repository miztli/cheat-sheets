# Clean Code

### SOLID Principles

Five principles intended to make source code more understandable, flexible, and maintainable.

**Single Responsibility Principle (SRP)** - One class, one responsibility

**Open-Closed Principle (OCP)** - Classes opened for extension but closed to modification

**Liskov Substitution Principle (LSP)** - Functions that use pointers or references to base classes must be able to use pointers or references of derived classes without knowing it

**Interface Segregation Principle (ISP)** - Clients should not be forced to depend upon interface methods that they do not use

**Dependency Inversion Principle(DIP)** - Classes should depend upon abstractions, not concretes

### DRY (Don't Repeat Yourself)

Every piece of knowledge or business logic must have a single, unambiguous representation within a system. It is about deduplicating intent and business knowledge, not just duplicate-looking lines of code.

### Clean Architecture

Design pattern that isolates core business logic (the domain) from external agencies like databases, UI frameworks, and web servers.  toward the core domain. The core knows nothing about the outer layers.

`Entities / Domain <--- Use Cases / Application <--- Interface Adapters <--- Framework and drivers`

https://claude.ai/oauth/authorize?code=true&client_id=9d1c250a-e61b-44d9-88ed-5944d1962f5e&response_type=code&redirect_uri=http%3A%2F%2Flocalhost%3A57622%2Fcallback&scope=org%3Acreate_api_key+user%3Aprofile+user%3Ainference+user%3Asessions%3Aclaude_code+user%3Amcp_servers+user%3Afile_upload+user%3Aplugins+user%3Aprivacy_consents%3Awrite&code_challenge=LeeJEirk3YdvRmnbvd9X-vkk0ckrsyTguGSfpiA2tN8&code_challenge_method=S256&state=E1MEG4ZAvi6t1JREcz2ZXhhC6ZS9L7hxttsJLhpNn-g