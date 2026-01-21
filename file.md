Database Management Systems: Theory and Practice
1. Why is db.json not suitable as a database for real projects?
While db.json (often used with libraries like JSON Server) is excellent for rapid prototyping, it is unsuitable for production environments due to the following limitations: 
Concurrency Issues: File-based storage typically does not support simultaneous "writes." If two users update data at the exact same millisecond, the file can become corrupted or one update will overwrite the other.
Performance Bottlenecks: To read or update a single entry, the system must often load the entire JSON file into memory, parse it, and write the whole file back to the disk. This becomes exponentially slow as data grows.
Reliability & Security: JSON files lack built-in ACID (Atomicity, Consistency, Isolation, Durability) compliance. If a server crashes during a write operation, the entire database file can be corrupted. Additionally, they lack granular access control and encryption.
No Relationships: There is no built-in logic to enforce relationships between data points, leading to "orphan" data and manual management of data integrity. 
2. Ideal Characteristics of a Database System
Beyond simple storage, a professional Database Management System (DBMS) must provide: 
Performance: The ability to execute complex queries and retrieve specific data points in milliseconds using indexing and optimization.
Concurrency: Handling thousands of simultaneous users reading and writing data without conflicts or data loss.
Reliability: Ensuring that once data is saved, it persists even in the event of system failures or power outages.
Data Integrity: Enforcing rules (constraints) to ensure data is accurate and consistent (e.g., preventing a "User ID" from being empty or a "Price" from being negative).
Scalability: The capacity to handle growth, either by upgrading hardware (Vertical) or by distributing data across multiple servers (Horizontal).
Fault Tolerance: The ability to remain operational via backups or redundant nodes even if part of the hardware fails. 
3. Types of Databases and Their Use Cases
Databases are generally categorized into two main types based on how they structure data: 
Relational Databases (SQL)
These databases store data in structured tables with predefined schemas. They use Structured Query Language (SQL) and emphasize strict data consistency. 
Examples: PostgreSQL, MySQL, Microsoft SQL Server.
Use Cases:
Financial Systems: Where transaction accuracy and "all-or-nothing" operations are critical.
Inventory Management: Where complex relationships between products, suppliers, and orders must be strictly maintained. 
Non-Relational Databases (NoSQL)
These databases are "schema-less" and store data as documents, key-value pairs, or graphs. They are designed for flexibility and massive horizontal scaling. 
Examples: MongoDB (Document), Redis (Key-Value), Neo4j (Graph).
Use Cases:
Real-time Analytics/Big Data: Handling massive amounts of unstructured data (like social media feeds).
Content Management Systems (CMS): Where the structure of a page or post might change frequently without needing a database migration.
Caching: Using Key-Value stores for ultra-fast retrieval of frequently accessed session data. 



