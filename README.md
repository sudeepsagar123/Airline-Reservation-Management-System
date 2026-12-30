# Airline Reservation Management System

This MySQL project follows an airline reservation from seat selection to payment and baggage check-in. It uses eight related tables and 30 SQL exercises to show how an airline can track bookings, check seat availability and look up a passenger’s trips.

**[Open the project report (PDF, 27 pages)](./Airline-Reservation-System.pdf)**

## How the database works

Each `Flight` has an `Airline`, a `Pilot` and a set of seats. A `Booking` connects a `Passenger` to a flight and records the selected `Seat`. Each booking can have one `Payment` record and multiple `Baggage` records.

For example, seat **1A** is booked on flight **101** and available on flight **102** in the sample data. The database uses a separate `seat_id` for each seat on each flight. A unique constraint prevents two bookings from using the same seat, and a foreign key checks that the seat belongs to the booked flight.

## Report guide

| Pages | Contents |
| --- | --- |
| 1 | Project theme, ER diagram and database creation |
| 2–8 | Table definitions, primary keys and foreign keys |
| 8–15 | Sample data and table contents |
| 16–21 | Queries 1–20 cover joins, subqueries, grouping and comparisons |
| 22–24 | Triggers 21–25 check seats and payments, calculate baggage fees and protect flights with bookings |
| 25–27 | Stored procedures 26–30 retrieve passenger trips, flight counts and fares |

## Run the project in the MySQL Command Line Client

1. Open the report and run the `CREATE DATABASE` and `USE` statements on page 1 to set up `AirlineReservationV2`.
2. Create the tables in the order shown on pages 2–5.
3. Run the complete `INSERT INTO` statements on pages 8–12. Insert bookings before payments and baggage because both tables reference `booking_id`.
4. Run the exercises starting on page 16. Keep the `DELIMITER` lines when creating triggers and stored procedures.

Copy only the SQL statements. Leave out the `mysql>` and `->` prompts and any output such as `Query OK`.

## Example: Find flights with no bookings

Query 15 checks whether each flight has a matching booking.

```sql
SELECT *
FROM Flight f
WHERE NOT EXISTS (
    SELECT 1
    FROM Booking b
    WHERE b.flight_id = f.flight_id
);
```

With the sample data, this returns **flight 107 from Delhi to Kolkata**. The flight is on the schedule, but no passenger has booked it.
