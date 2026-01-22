## Keyclock Environment Terminologies

* Realm - A realm is a top level self‑contained security environment. It acts as a partition space where users, applications, identity providers, and other resources are managed independently. Realms allow you to isolate different sets of users and applications, each with their own authentication and authorization configurations.
* Client - Clients represent your applications or services that you want to use Keycloak for authentication and authorization. Each client within a realm can have its own authentication settings, roles, and permissions. For example, a web application and a mobile app might exist side by side as two different clients within the same realm
* Users are individuals who interact with applications or services secured by Keycloak. Keycloak manages user authentication, registration, and password management. Users can belong to groups and be assigned roles to control their access to resources
* Groups are collections of users within a realm. They help organize users and simplify the assignment of roles and permissions. By assigning roles to groups, you can manage access for multiple users at once
* Roles define specific permissions and access rights within a realm. Users and groups can be assigned roles, allowing fine‑grained control over what resources they can access. Roles can be associated with clients or used globally within the realm
* In a way, scopes are the exact opposite of roles. They define the level of access that a client has to a user's resources. They can be used to restrict the information that a client can access about a user. Scopes help manage the granularity of data sharing between clients and users
* A session represents a user's interaction with a Keycloak secured application during a single login session. Keycloak manages user sessions, ensuring that users are authenticated and authorized as they navigate between different applications within the same realm
* Events provide audit and monitoring information about actions and operations within a realm. These events include user logins, account updates, token refreshes, and more. They're useful for tracking user activities and troubleshooting security‑related issues

## KeyCloack Setup
* https://www.keycloak.org/guides
* https://github.com/keycloak/keycloak-quickstarts
* Create Realm by importing json https://github.com/keycloak/keycloak-quickstarts/blob/main/nodejs/resource-server/config/realm-import.json
* Bydefault keyckloack is non persistence it does require volume and database to persist configuration

