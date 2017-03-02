Welcome to the SecuREST-NetSqlAzMan wiki!

The [NetSqlAzMan](https://github.com/JamesTryand/NetSqlAzMan) project in GitHub is the exact same codebase as exists in CodePlex. It was developed by an Italian developer who seems to have been abandoned it somewhere around 2012-2013. 

The NetSqlAzMan codebase it based on LINQ-to-SQL and (internally) is using an OO architecture.

**SecuREST-NetSqlAzMan** is a fork of the NetSqlAzMan project. 

**SecuREST-NetSqlAzMan** is being developed as a solution that will offer the same features as NetSqlAzMan but it will be architected with a Cloud-based architecture and with the capabilities to support the modern authentication protocols like (OAuth 2.0, OpenId Connect, JWT, Azure Active Directory, etc.)

The new solution should allow current NetSqlAzMan solutions to easily migrate into **SecuREST-NetSqlAzMan** by using their existing configuration in MVC web apps and by providing an Admin UI where you can update the NetSqlAzMan configuration settings. I am adding integration with OAuth 2.0 + OpenId Connect authentication standards and I am working towards having it work seamlessly with the modern authentication standards which are claims-based. 

The new version will offer a RESTful API with OData capabilities. I will also start migrating the internal architecture into a better ORM (i.e. EF or Dapper), integrating into it a better caching provider (Redis) and will provide a Service Oriented Architecture (SOA) that will provide better scalability for modern Cloud-based solutions.
