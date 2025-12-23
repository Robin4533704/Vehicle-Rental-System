# Vehicle Rental System - Database Design

This project manages a vehicle rental system, including users (Admins/Customers), vehicles, and their bookings.

## Tables Overview
- **Users**: Stores name, email, password, and roles.
- **Vehicles**: Stores vehicle details, rental price, and status.
- **Bookings**: Tracks rental transactions, linking users and vehicles.

## Entity Relationship Diagram (ERD)
The database follows a relational structure:
- **Users to Bookings**: 1 to Many
- **Vehicles to Bookings**: 1 to Many

## Key Queries Included:
1. **JOIN**: Retrieve customer and vehicle names for all bookings.
2. **EXISTS**: Identify vehicles that have never been booked.
3. **WHERE**: List available 'car' type vehicles.
4. **GROUP BY & HAVING**: Find vehicles with more than 2 bookings.