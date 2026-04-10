# Elevator Database Design

This schema models an elevator system inside buildings. It separates physical assets, operational requests, ride tracking, status history, and maintenance events.

## Thought Process

- Goals: model physical assets (buildings, shafts, elevators), operational workflow (requests -> rides), and time-series/history (status, logs) separately so each concern can be scaled and queried independently.
- Trade-offs: keep runtime tables (requests, current status) compact for fast reads/writes; push history/audit to append-only tables (`ride_log`, `elevator_Status`) to preserve events without slowing operational writes.
- Normalization vs performance: normalized core entities reduce duplication and make updates safe; use join tables (e.g., `elevator_floor_map`) for flexibility; add targeted indexes and materialized views for heavy-read analytics.
- Consistency model: rely on strong FK constraints for asset ownership (building -> floors/shafts/elevators). For high-scale systems, consider eventual consistency patterns (events, change-data-capture) for analytics subsystems.

## Table-by-table Details (purpose, columns, constraints, usage)

### `building`
- Purpose: master record for a physical site. All other assets belong to a building.
- Key columns & types: `building_id` (PK, serial), `name` (varchar), `location` (varchar), `type` (enum `building_type`).
- Constraints & indexes: PK on `building_id`. Add unique index on (`name`, `location`) if site names repeat rarely.
- Usage: used in nearly every query to scope assets and activity to a building.
- Example query: find all elevators in a building: `SELECT * FROM elevator WHERE building_id = :id;`.

### `floor`
- Purpose: represents physical floors inside a building.
- Key columns: `floor_id` (PK), `building_id` (FK -> building.building_id), `floor_number` (int), `label` (varchar).
- Constraints & indexes: FK to `building` (ON DELETE CASCADE if floors must be removed when a building is deleted). Index on (`building_id`, `floor_number`) for fast lookup by number.
- Usage: map requests and elevator coverage to specific floors.
- Notes: prefer a simple `floor_number` int rather than compound keys; add `is_accessible` or `zone` columns later if needed.

### `elevator_shaft`
- Purpose: physical shafts in a building; a shaft can contain an elevator car (or be reserved).
- Key columns: `shaft_id` (PK), `building_id` (FK), `shaft_number` (int).
- Constraints & indexes: FK to `building`. Unique constraint on (`building_id`, `shaft_number`).
- Usage: group elevators by physical shaft; helpful for maintenance and mapping elevator to shaft-level telemetry.

### `elevator`
- Purpose: an elevator car/installation (capacity, manufacturer, install date).
- Key columns: `elevator_id` (PK), `building_id` (FK), `shaft_id` (FK), `capacity` (int), `manufacture` (varchar), `install_date` (date).
- Constraints & indexes: FK to `building` and `shaft`; index on (`building_id`, `shaft_id`). Consider ON UPDATE/DELETE rules: typically restrict deleting shafts if elevators reference them.
- Usage: assigned to rides and maintenance records; driver for runtime status updates.

### `elevator_floor_map`
- Purpose: many-to-many mapping of which elevator serves which floors (supports express/zoned elevators).
- Key columns: `map_id` (PK), `elevator_id` (FK), `floor_id` (FK).
- Constraints & indexes: composite unique index on (`elevator_id`, `floor_id`) to avoid duplicates; index by `floor_id` for queries like "which elevators serve this floor".
- Usage: route-matching, access control, UI elevator grouping.

### `floor_request`
- Purpose: records a passenger's request (press button) to move between floors.
- Key columns: `request_id` (PK), `building_id` (FK), `source_floor_id` (FK -> floor.floor_id), `destination_floor_id` (FK -> floor.floor_id), `request_time` (timestamp), `direction` (enum `direction`), `elevator_id` (nullable FK assigned by scheduler).
- Constraints & indexes: index on (`building_id`, `request_time`) for recent requests; index on `elevator_id` to fetch assigned requests.
- Usage: transient workflow table — create on user action, update when elevator assigned/completed, move to `ride_detail` when executed (or keep for audit).

### `ride_detail`
- Purpose: links an executed request to the actual elevator ride that fulfilled it.
- Key columns: `ride_id` (PK), `building_id` (FK), `request_id` (FK), `elevator_id` (FK), `start_time` (timestamp), `end_time` (timestamp), `time_taken` (interval or computed), `passenger_count` (optional).
- Constraints & indexes: FK to `floor_request` and `elevator`; index on (`elevator_id`, `start_time`) for performance.
- Usage: operational reporting, SLA checks, usage analytics.

### `ride_log`
- Purpose: append-only log of ride events (per-door open/close, stop, emergency) if fine-grained audit is needed.
- Key columns: `ride_log_id` (PK), `ride_id` (FK), `event_time` (timestamp), `event_type` (varchar or enum), `meta` (jsonb).
- Constraints & indexes: index on `ride_id` for log retrieval.
- Usage: detailed diagnostics and troubleshooting.

### `elevator_Status`
- Purpose: time-series of elevator operational state snapshots (idle/working/maintenance) and current floor.
- Key columns: `elevator_Status_id` (PK), `elevator_id` (FK), `building_id` (FK), `status_time` (timestamp), `status` (enum), `current_floor` (int), `details` (jsonb optional).
- Constraints & indexes: index on (`elevator_id`, `status_time`) for recent state lookups; consider partitioning by time for large volume.
- Usage: monitor live state, compute uptime, feed dashboards.

### `maintenace_log`
- Purpose: records maintenance events, work orders, issues, and lifecycle of fixes.
- Key columns: `maintenace_id` (PK), `building_id` (FK), `elevator_id` (FK), `start_time` (timestamp), `end_time` (timestamp), `issue_description` (text), `status` (enum), `performed_by` (varchar), `cost` (numeric optional).
- Constraints & indexes: index on (`elevator_id`, `status`) to find active maintenance; FK to elevator and building.
- Usage: planning maintenance windows, SLA reporting, warranty tracking.

## Relationships — details, cardinality, and examples

- Building -> Floor: one-to-many. Each `floor` has `building_id`. Enforce with FK `floor.building_id REFERENCES building(building_id) ON DELETE CASCADE` (choose cascade based on business rules).

- Building -> Elevator_Shaft: one-to-many. `elevator_shaft.building_id` references `building`.

- Building -> Elevator: one-to-many. `elevator.building_id` references `building`. This scopes all elevator activity.

- Elevator_Shaft -> Elevator: one-to-many or one-to-one depending on design. If one elevator per shaft, enforce `UNIQUE(elevator.shaft_id)`; if multiple cars per shaft (rare), allow multiple.

- Elevator <-> Floor (via `elevator_floor_map`): many-to-many. Use `elevator_floor_map` to model express/zoned service. Example queries:
  - Which elevators serve floor 10 in building 1:
    `SELECT e.* FROM elevator e JOIN elevator_floor_map m ON e.elevator_id=m.elevator_id WHERE m.floor_id = :floor_id AND e.building_id = :bldg;`
  - Floors served by elevator 3:
    `SELECT f.* FROM floor f JOIN elevator_floor_map m ON f.floor_id = m.floor_id WHERE m.elevator_id = :id;`

- floor_request -> ride_detail -> ride_log: lifecycle relationship. `floor_request` is created, scheduler assigns elevator (update `floor_request.elevator_id`), `ride_detail` is created when ride starts/completes, `ride_log` stores per-event data.

- elevator -> elevator_Status: one-to-many time-series. Query most recent status with:
  `SELECT * FROM elevator_Status WHERE elevator_id = :id ORDER BY status_time DESC LIMIT 1;`

- elevator -> maintenace_log: one-to-many. Use `status` and `start_time`/`end_time` to detect overlaps (conflicting maintenance) and to compute downtime.

## Indexing, constraints, and practical considerations

- Add foreign-key constraints for data integrity: `REFERENCES building(building_id)`, `REFERENCES floor(floor_id)`, etc.
- Indexes to add: (`building_id`) on most asset tables; (`elevator_id`, `status_time`) on `elevator_Status`; (`building_id`, `request_time`) on `floor_request`.
- Partitioning: for `elevator_Status` and `ride_log` consider time-based partitioning if you expect millions of rows/day.
- Retention & aggregation: keep raw events for a defined retention (e.g., 1 year), and maintain aggregated metrics for long-term analytics.

## Example workflows and queries

- Assigning a request to an elevator (simplified):
  1. Insert into `floor_request` with `elevator_id = NULL`.
  2. Scheduler finds candidate elevators using `elevator_Status` and `elevator_floor_map`.
  3. Update `floor_request` with assigned `elevator_id` and create `ride_detail` when ride starts.

- Compute elevator utilization over past 24 hours:
  `SELECT elevator_id, SUM(EXTRACT(EPOCH FROM (end_time - start_time))) AS seconds_used FROM ride_detail WHERE start_time >= now() - interval '24 hours' GROUP BY elevator_id;`

## Updated Notes and Improvements

- Clean up DBML foreign refs: keep PKs and FK refs explicit (e.g., `floor.floor_id` should not reference `elevator.elevator_id`).
- Make naming consistent: use snake_case or lower_case for enum and table names; correct typos like `maintenace` → `maintenance` across schema.
- Consider adding `status_reason` or `error_code` to `elevator_Status` and `maintenace_log` for richer diagnostics.

---

If you'd like, I can also:
- normalize naming (rename `elevator_Status` → `elevator_status`, `maintenace_log` → `maintenance_log`),
- generate corrected DBML with explicit FK syntax, or
- produce sample INSERT/DDL statements and a small test dataset.
## 1. Core Entities

### `building`
- Primary key: `building_id`
- Attributes:
  - `name`
  - `location`
  - `type` ? uses `building_type` enum
- Purpose: the top-level owner of floors, shafts, elevators, requests, rides, and maintenance.

### `floor`
- Primary key: `floor_id`
- Foreign key: `building_id` ? each floor belongs to one building
- Attributes:
  - `floor_number`
  - `label`
- Purpose: represents individual floors inside a building.

### `elevator_shaft`
- Primary key: `shaft_id`
- Foreign key: `building_id` ? the shaft belongs to a building
- Attributes:
  - `shaft_number`
- Purpose: captures the physical shaft location or channel in a building.

### `elevator`
- Primary key: `elevator_id`
- Foreign keys:
  - `building_id` ? elevator installed in one building
  - `shaft_id` ? elevator assigned to one shaft
- Attributes:
  - `capacity`
  - `manufacture`
  - `install_date`
- Purpose: defines each elevator unit and its physical context.

### `elevator_floor_map`
- Primary key: `map_id`
- Foreign keys:
  - `elevator_id`
  - `floor_id`
- Purpose: maps which floors each elevator can serve.

## 2. Relationships

### Building to Floor
- One-to-many
- A building contains many floors.

### Building to Elevator Shaft
- One-to-many
- A building has one or more elevator shafts.

### Building to Elevator
- One-to-many
- A building can have multiple elevators.

### Elevator Shaft to Elevator
- Each elevator references a shaft.
- Logical meaning: elevators are installed into shafts.

### Elevator to Floor via `elevator_floor_map`
- Many-to-many
- Models which floors a specific elevator can access.
- This supports express elevators, zoning, and restricted-floor service.

## 3. Operational Tables

### `floor_request`
- Primary key: `request_id`
- Foreign keys:
  - `building_id`
  - `source_floor_id`
  - `destination_floor_id`
  - `elevator_id`
- Attributes:
  - `request_time`
  - `direction` ? `direction` enum (`up` / `down`)
- Purpose: records a passenger request from one floor to another.

### `ride_detail`
- Primary key: `ride_id`
- Foreign keys:
  - `building_id`
  - `request_id`
  - `elevator_id`
- Attributes:
  - `time_taken`
- Purpose: stores execution details of a request when an elevator fulfills it.

### `ride_log`
- Primary key: `ride_log_id`
- Foreign key: `ride_id`
- Purpose: provides a separate history log for ride events.

## 4. Status and Maintenance

### `elevator_Status`
- Primary key: `elevator_Status_id`
- Foreign keys:
  - `elevator_id`
  - `building_id`
- Attributes:
  - `status_time`
  - `status` ? `elevator_Status` enum
  - `current_floor`
- Purpose: tracks elevator state over time.

### `maintenace_log`
- Primary key: `maintenace_id`
- Foreign keys:
  - `building_id`
  - `elevator_id`
- Attributes:
  - `start_time`
  - `end_time`
  - `issue_description`
  - `status` ? `maintenace_status` enum
- Purpose: tracks maintenance events and lifecycle.

## 5. Enum Usage

### `building_type`
- Values: `hospital`, `mall`, `hotel`
- Use: categorizes building type for elevator strategy.

### `direction`
- Values: `up`, `down`
- Use: records travel intent for request routing.

### `elevator_Status`
- Values: `idle`, `working`, `maintenace`
- Use: normalizes operational state values.

### `maintenace_status`
- Values: `scheduled`, `ongoing`, `completed`
- Use: tracks maintenance lifecycle.

## 6. Approach in Depth

### Domain-driven modeling
- The schema separates physical assets, operational workflows, and event history.
- This improves clarity and makes it easier to extend the model later.

### Normalization
- The design avoids duplicate data by keeping each entity focused.
- `elevator_floor_map` resolves the many-to-many relationship between elevators and floors.

### Auditability
- History tables such as `elevator_Status` and `ride_log` preserve time-based events.
- This supports debugging, analytics, and operational reporting.

### Flexibility
- `elevator_floor_map` supports skipping floors, zoning, and access restrictions.
- `maintenace_log` separates maintenance work from normal elevator operation.

### Practical workflow
1. A passenger presses the button on `source_floor_id`.
2. The system creates a `floor_request`.
3. A matching elevator is assigned and `ride_detail` is created.
4. Elevator movement updates `elevator_Status`.
5. If a fault occurs, `maintenace_log` records the repair process.

## 7. Notes and Improvements

- The current DBML has some inconsistent references, such as `floor_id` referencing `elevator.elevator_id`.
- A cleaner model keeps primary keys separate from foreign keys and only adds references where they reflect actual business relationships.

## 8. Summary

This design models an elevator system with a strong building/floor/elevator hierarchy, flexible floor coverage, request-to-ride lifecycle tracking, and status plus maintenance history for operational visibility.
