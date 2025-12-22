# Restaurant Inventory System

## Overview
Comprehensive database design project for optimizing restaurant inventory operations. Designed normalized data models with detailed Entity-Relationship Diagrams to manage relationships among managers, staff, suppliers, POS systems, and inventory.

## Project Description
Created a scalable database architecture to streamline restaurant inventory management. The system defines clear relationships between key entities and includes risk assessments and use cases to identify vulnerabilities and improve operational resilience.

## Entity-Relationship Diagrams

### Relational Schema Model
![Relational Schema](relational-schema.png)

This relational schema shows the complete database structure with all entities, attributes, and data types. The model includes:
- **ResStoreManager**: Manager information and restaurant assignments
- **Restaurant**: Restaurant details and employee counts
- **ResStaff**: Staff information and working hours
- **PosSystem**: Point of Sale system integration with inventory
- **Supplier**: Supplier information and delivery tracking
- **ResOrder**: Restaurant orders and customer information
- **RES_Ingredients**: Ingredient tracking for orders

**Key Features:**
- Properly defined primary keys (indicated by key symbols)
- Foreign key relationships connecting related entities
- Normalized structure to eliminate data redundancy
- Comprehensive attribute definitions with appropriate data types

---

### Entity-Relationship Diagram
![Entity-Relationship Diagram](erd-diagram.png)

This ERD provides a conceptual view of the database showing entities and their relationships:
- **Manages Relationship**: Connects ResStoreManager to PosSystem
- **Has Relationships**: Links Restaurant to Staff and Restaurant to ResStoreManager
- **Notifies Relationships**: Connects POSSystem to both Supplier and ResStaff
- **Adjusts Relationship**: Links POSSystem to Restaurant Orders

**Relationship Cardinalities:**
- One-to-many relationships between managers and restaurants
- Many-to-many relationships handled through proper junction tables
- Clear business logic flow from suppliers through POS to orders

## Key Features

### Entity Management
- **Manager Control**: ResStoreManager oversees restaurant operations and POS systems
- **Staff Management**: Track employee information, hours worked, and assignments
- **Supplier Relations**: Monitor supplier details, shipment status, and delivery timing
- **POS Integration**: Real-time inventory tracking through point-of-sale system
- **Order Processing**: Customer order management with ingredient tracking

### Database Design Principles
- **Normalized Structure**: Eliminates data redundancy (3NF compliance)
- **Referential Integrity**: Proper foreign key constraints maintain data consistency
- **Scalability**: Architecture supports multiple restaurant locations
- **Data Integrity**: Primary and foreign keys ensure accurate relationships

### Risk Assessment & Use Cases
- Identified system vulnerabilities and failure points
- Developed mitigation strategies for data consistency
- Implemented proper relationships to prevent orphaned records
- Security considerations for staff and manager access levels

## System Capabilities

### Inventory Management
- Track ingredient usage through POS system
- Monitor stock levels across multiple restaurants
- Automated alerts for low inventory
- Supplier order integration

### Staff Operations
- Employee hour tracking (Res_Hours entity)
- Role-based access through manager oversight
- Restaurant assignment and scheduling
- Performance tracking capabilities

### Supplier Coordination
- Delivery status monitoring (Timely, Cancelled, Delayed)
- Supplier performance tracking
- Order history and relationship management
- Ingredient sourcing and procurement

## Technologies Used
- **Visual Paradigm**: Database modeling and ERD creation
- **ERD Modeling**: Entity-relationship diagram development
- **Relational Schema Design**: Table structure and attribute definition
- **SQL**: Database implementation planning
- **Normalization**: Data structure optimization

## Business Impact
- Streamlined multi-location restaurant management
- Integrated inventory and POS systems
- Improved supplier relationship tracking
- Enhanced operational visibility through proper data relationships
- Scalable design accommodates restaurant chain expansion

## Author
**Khalia Anderson**  
Information Systems & Analytics Student  
Specializing in Database Design and Information Systems
