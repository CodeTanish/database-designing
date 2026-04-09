# Parking System Database Design (DBML Explanation)

This document provides a detailed explanation of the `parking.dbml` file, which defines the database schema for a parking management system. The schema is designed to manage vehicle owners, their vehicles, parking spaces, zones, and payment transactions. It uses DBML (Database Markup Language) syntax to define tables, relationships, enums, and constraints.

## Overview of the Parking System

The parking system is structured to handle:
- **Owner Management**: Storing information about vehicle owners.
- **Vehicle Tracking**: Recording vehicle details and entry/exit times.
- **Parking Allocation**: Managing parking spaces and zones.
- **Payment Processing**: Handling payments for parking services.

The system supports different types of vehicles and special parking zones for specific user types (e.g., guests, VIPs).

## Tables and Their Roles

### 1. `owner` Table
**Purpose**: This table stores information about the individuals or entities that own vehicles using the parking system. It acts as the central entity for user management.

**Functionality**:
- Manages user registration and authentication.
- Tracks contact and identification details for billing and communication.
- Provides a reference point for linking vehicles and payments to owners.

**Columns**:
- `owner_id` (serial, primary key): Unique identifier for each owner, auto-incremented.
- `owner_name` (varchar): Full name of the owner.
- `owner_email` (varchar): Email address for notifications and login.
- `owner_password` (varchar): Hashed password for authentication (security note: in production, use proper hashing).
- `owner_address` (varchar): Physical address of the owner.
- `owner_phone` (varchar): Contact phone number.
- `owner_identity_card` (varchar): Identification number (e.g., ID card or driver's license).
- `create_at` (timestamp, default: `now()`): Timestamp when the record was created.
- `update_at` (timestamp, default: `now()`): Timestamp when the record was last updated.

**Relationships**:
- Referenced by `vehicle.owner_id` (one-to-many: one owner can have multiple vehicles).
- Referenced by `payment.owner_id` (one-to-many: one owner can have multiple payments).

### 2. `vehicle` Table
**Purpose**: This table records details about each vehicle entering the parking system, including its type, license, and timing information.

**Functionality**:
- Tracks vehicle entry and exit for billing calculations.
- Categorizes vehicles for special parking allocation.
- Links vehicles to their owners for accountability.

**Columns**:
- `vehicle_id` (serial, primary key): Unique identifier for each vehicle entry.
- `owner_id` (int): Foreign key referencing `owner.owner_id`.
- `vehicle_type` (varchar): Type of vehicle (e.g., car, motorcycle).
- `vehicle_licence_number` (varchar): License plate number.
- `vehicle_model` (varchar): Model of the vehicle.
- `vehicle_color` (varchar): Color of the vehicle.
- `vehicle_enter_time` (timestamp): Time when the vehicle entered the parking.
- `vehicle_exit_time` (timestamp, default: 'null'): Time when the vehicle exited (null if still parked).
- `is_special` (boolean, default: 'false'): Flag indicating if the vehicle qualifies for special parking.
- `create_at` (timestamp, default: `now()`): Creation timestamp.
- `update_at` (timestamp, default: `now()`): Last update timestamp.

**Constraints**:
- Check constraint: `is_vehicle_id in (guest, cosplayer, vip, creator, staff member)` with name 'allocat space in special parking zone'. This seems to be a placeholder or error; likely intended to check `vehicle_type` or another field for special allocation. Note: The check references `is_vehicle_id` which doesn't exist; probably meant to be `vehicle_type` or a different logic.

**Relationships**:
- References `owner.owner_id` (many-to-one).
- Referenced by `parking.vehicle_id` (one-to-one or many-to-one, depending on allocation).
- Referenced by `payment.vehicle_id` (one-to-many: one vehicle can have multiple payments if multiple sessions).

### 3. `parking` Table
**Purpose**: This table manages the allocation of parking spaces to vehicles within specific zones.

**Functionality**:
- Assigns parking spaces to vehicles.
- Tracks which zone and space a vehicle is parked in.
- Ensures proper allocation based on vehicle type and availability.

**Columns**:
- `parking_id` (serial, primary key): Unique identifier for each parking allocation.
- `parking_zone` (zone enum, default: 'null'): The zone where the vehicle is parked (references the `zone` enum).
- `vehicle_id` (int): Foreign key referencing `vehicle.vehicle_id`.
- `owner_id` (int): Redundant foreign key to owner (could be derived, but stored for efficiency).
- `parking_space` (text): Specific space identifier (e.g., "A-12").
- `create_at` (timestamp, default: `now()`): Creation timestamp.
- `update_at` (timestamp, default: `now()`): Last update timestamp.

**Constraints**:
- Similar check constraint as vehicle: `is_vehicle_id in (guest, cosplayer, vip, creator, staff member)` with name 'allocat space in special parking zone'. Again, likely a typo; probably meant to validate based on vehicle type or special status.

**Relationships**:
- References `vehicle.vehicle_id` (many-to-one).
- Referenced by `parking_zone.parking_id` (one-to-one or one-to-many).

### 4. `parking_zone` Table
**Purpose**: This table defines different parking zones, their capacities, availability, and pricing.

**Functionality**:
- Manages zone-specific information like total and remaining spaces.
- Handles pricing for different zones.
- Tracks availability for real-time allocation.

**Columns**:
- `parking_zone_id` (serial, primary key): Unique identifier for each zone entry.
- `parking_id` (int): Foreign key referencing `parking.parking_id`.
- `parking_zone` (zone enum): The type of zone (e.g., EV, SUV).
- `total_space` (int): Total number of spaces in the zone.
- `remaining_space` (int): Number of available spaces.
- `is_space_available` (boolean, default: 'true'): Flag for quick availability check.
- `prices` (int): Cost per unit time or flat rate for the zone.
- `is_special` (boolean, default: 'false'): Indicates if it's a special zone.
- `create_at` (timestamp, default: `now()`): Creation timestamp.
- `update_at` (timestamp, default: `now()`): Last update timestamp.

**Relationships**:
- References `parking.parking_id` (many-to-one).

### 5. `payment` Table
**Purpose**: This table records all payment transactions for parking services.

**Functionality**:
- Tracks payment status, mode, and amounts.
- Calculates total parking time and charges.
- Links payments to owners and vehicles for auditing.

**Columns**:
- `payment_id` (serial, primary key): Unique identifier for each payment.
- `owner_id` (int): Foreign key referencing `owner.owner_id`.
- `vehicle_id` (int): Foreign key referencing `vehicle.vehicle_id`.
- `payment_Status` (payment_status enum, default: 'pending'): Current status of the payment.
- `payment_mode` (payment_mode enum, default: 'cash'): Method of payment.
- `payment_amount` (int): Amount paid.
- `vehicle_enter_time` (timestamp): Entry time (redundant with vehicle table, for calculation).
- `vehicle_exit_time` (timestamp): Exit time (redundant, for calculation).
- `total_time` (int): Total parking duration (likely in minutes or hours).
- `create_at` (timestamp): Creation timestamp (note: no default, so must be set).
- `update_at` (timestamp): Last update timestamp (no default).

**Relationships**:
- References `owner.owner_id` (many-to-one).
- References `vehicle.vehicle_id` (many-to-one).

## Enums

### `zone` Enum
Defines the types of parking zones:
- `two_vehicle`: For two-wheeled vehicles (motorcycles, scooters).
- `four_vehicle`: For four-wheeled vehicles (cars).
- `EV`: Electric vehicles.
- `suv`: Sport Utility Vehicles.
- `special`: Reserved for special users (VIPs, staff, etc.).

### `payment_status` Enum
Tracks the state of payments:
- `failed`: Payment unsuccessful.
- `success`: Payment completed.
- `pending`: Payment initiated but not completed.

### `payment_mode` Enum
Specifies how payment was made:
- `cash`: Physical currency.
- `card`: Credit/debit card.
- `online`: Digital payment (e.g., mobile wallet, bank transfer).

## Relationships Overview

- **owner** (1) → (many) **vehicle**: One owner can have multiple vehicles.
- **vehicle** (1) → (1) **parking**: Each vehicle is allocated one parking space (though the schema allows multiple, it's likely intended as one-to-one).
- **parking** (1) → (1) **parking_zone**: Each parking allocation is in one zone.
- **owner** (1) → (many) **payment**: One owner can have multiple payments.
- **vehicle** (1) → (many) **payment**: One vehicle can have multiple payment records (for multiple sessions).

## Notes and Considerations

1. **Data Redundancy**: Some fields like `owner_id` in `parking` and timestamps in `payment` are redundant but may improve query performance.
2. **Check Constraints**: The check constraints in `vehicle` and `parking` tables reference `is_vehicle_id` which doesn't exist. This appears to be an error; likely intended to check `vehicle_type` against a list or `is_special`.
3. **Timestamps**: Most tables have `create_at` and `update_at` with defaults, but `payment` table requires manual setting.
4. **Special Parking**: The system has logic for special parking zones, but the implementation in checks seems incomplete.
5. **Scalability**: For a real-world system, consider indexing on foreign keys and frequently queried columns.
6. **Security**: Password storage should use hashing; consider adding more security fields.

This schema provides a solid foundation for a parking management system, with room for enhancements based on specific business requirements.