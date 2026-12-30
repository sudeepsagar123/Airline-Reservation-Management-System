# Airline Reservation Management System

A MySQL database for managing flight schedules, passenger bookings, seat assignments, payments and checked baggage. The project uses **8 related tables** and **30 SQL exercises** to explore how reservations work and how an airline can report on them.

**[Open the 27-page project report](./Airline-Reservation-System.pdf)** · [Database design](#database-design) · [MySQL setup](#mysql-setup) · [All 30 exercises](#all-30-exercises) · [Troubleshooting](#troubleshooting)

## How a reservation works

Consider **booking 201** in the sample data. Asha Rao booked a business-class seat on Air India flight 101 from Hyderabad to Delhi. The database stores each part of that trip separately.

| What happened | Where the database records it |
| --- | --- |
| Asha booked on 1 July 2026 for travel on 1 August 2026. | `Booking` stores the booking date. `Flight` stores the departure and arrival times. |
| She selected seat 1A. | `Booking.seat_id` points to the record with `seat_id = 1` on flight 101. `Seat` stores the seat number, class and availability. |
| She paid ₹12,000 by UPI. | `Booking` stores the ticket price. `Payment` records the payment method, status and date. |
| She checked in two bags weighing 28 kg and 10 kg. | Two `Baggage` rows share booking ID 201. The fees are ₹2,000 and ₹0. |

This example explains why the final trip report shows booking 201 twice. Each row describes a different bag. **Count the fare once per booking** when calculating ticket revenue, or the two bags will make one ticket look like two.

## Database design

The ER diagram is on **page 1** of the [project report](./Airline-Reservation-System.pdf). The database is named `AirlineReservationV2`. The sample data uses Indian rupees for fares and fees, and kilograms for baggage.

| Table | Primary key | What one row represents | Sample rows |
| --- | --- | --- | ---: |
| `Airline` | `airline_id` | An airline with its headquarters and contact number | 4 |
| `Pilot` | `pilot_id` | A pilot with a unique licence number and years of experience | 5 |
| `Passenger` | `passenger_id` | A traveller with contact details | 7 |
| `Flight` | `flight_id` | A scheduled trip with a route, airline and pilot | 7 |
| `Seat` | `seat_id` | A numbered seat on one flight, with its class and availability | 21 |
| `Booking` | `booking_id` | A passenger’s reservation, fare, status and optional seat assignment | 13 |
| `Payment` | `payment_id` | The payment method, status and date for a booking | 13 |
| `Baggage` | `baggage_id` | One checked bag with its weight and fee | 10 |

### Relationships and business rules

- **Airlines and pilots.** One airline operates many flights. A pilot can fly multiple flights. Each flight references one airline and one pilot.
- **Passengers and flights.** A passenger can book several flights, and a flight can have many passengers. `Booking` connects them and keeps the fare and booking date for each reservation.
- **Bookings and payments.** A booking can have zero or one payment record because `Payment.booking_id` is unique. A payment record can still be pending, failed or refunded.
- **Bookings and baggage.** A booking can have zero, one or several bags. Each bag has its own weight and fee.

### Why does Booking include seat_id?

The flight ID tells us **which flight** the passenger is taking. The seat ID tells us **where they will sit**. The same seat number can appear on different flights.

```sql
SELECT flight_id, seat_number, availability
FROM Seat
WHERE seat_number = '1A' AND flight_id IN (101, 102)
ORDER BY flight_id;
```

| Flight | Seat | Availability |
| --- | --- | --- |
| 101 | 1A | Booked |
| 102 | 1A | Available |

Three constraints keep the assignments consistent.

1. `UNIQUE (flight_id, seat_number)` prevents a flight from listing the same seat number twice.
2. The foreign key on `Booking(flight_id, seat_id)` checks that the selected seat belongs to the booked flight.
3. `UNIQUE (seat_id)` in `Booking` prevents two bookings from holding the same seat. A booking can use `NULL` while it has no assigned seat.

## MySQL setup

The SQL is printed in the PDF. Use the **MySQL Command Line Client** to run it in a fresh database. The setup and exercises were checked with MySQL 8.0.46.

| Report pages | What to run |
| --- | --- |
| 1 | Create and select the database using the two commands below. |
| 2–5 | Run the eight `CREATE TABLE` statements in order. |
| 5–8 | Use `SHOW TABLES` and `DESC` to check the table names, columns and keys. |
| 8–12 | Run each complete `INSERT INTO` statement, including every row through the final semicolon. |
| 12–15 | Compare the records with the sample tables in the PDF. |
| 16–27 | Run queries 1–20, create triggers 21–25, then create and call procedures 26–30. |

```sql
CREATE DATABASE AirlineReservationV2;
USE AirlineReservationV2;
```

Create and populate the tables in this order so that foreign keys can find the rows they reference.

`Airline` → `Pilot` → `Passenger` → `Flight` → `Seat` → `Booking` → `Payment` → `Baggage`

> **Copying from the PDF.** Skip the `mysql>` and `->` prompts, page numbers and output such as `Query OK`. Keep the `DELIMITER` commands around triggers and stored procedures so MySQL reads each definition as one unit.

### Check the sample data

```sql
SELECT booking_status, COUNT(*) AS bookings
FROM Booking
GROUP BY booking_status;
```

The original 13 bookings include **11 confirmed, 1 cancelled and 1 pending**. The seat table contains 11 booked seats and 10 available seats. The cancelled and pending bookings have no seat assignment.

## All 30 exercises

The numbers match the PDF. The results below use the original sample data. Unless a query filters by status, its booking count includes cancelled and pending reservations.

### 1–10 · Joining related tables

Pages 16–18 show how to combine records with `INNER JOIN` and `LEFT JOIN`. Compare exercises 1 and 5 to see what happens when a passenger has no booking.

| No. | Question | Sample result |
| ---: | --- | --- |
| 1 | Who made each booking, and when? | 13 rows with passenger details and booking dates. |
| 2 | Which flights still have seats available? | Flights 102–107. `DISTINCT` lists each flight once. |
| 3 | Which pilot is assigned to each flight? | All 7 flights include pilot details, licence number and experience. |
| 4 | What route, fare and status belong to each reservation? | Booking 201 is a confirmed ₹12,000 trip from Hyderabad to Delhi. |
| 5 | Which passengers are registered, including those without bookings? | Anu Roy appears with `NULL` booking fields. |
| 6 | Which airline and pilot operate each route? | Air India and Kiran Rao appear on flight 101. |
| 7 | Which bookings have a payment record? | All 13 have records, including one refund and one pending payment. |
| 8 | Which seat and travel class did each passenger receive? | 11 bookings have assigned seats. |
| 9 | What baggage did passengers check in, and what did it cost? | 10 bags across 9 bookings. |
| 10 | How can we combine flight, passenger, airline, pilot and payment details? | 13 booking summaries. A `LEFT JOIN` keeps bookings even if payment details are missing. |

### 11–20 · Subqueries and comparisons

Pages 19–21 use `IN`, `EXISTS`, `NOT EXISTS`, `AVG`, `GROUP BY` and `HAVING` to compare records and find missing relationships.

| No. | Question | Sample result |
| ---: | --- | --- |
| 11 | Who booked an Air India flight? | Asha Rao, Ravi Kumar and Priya Sen. |
| 12 | Which flights had at least one fare above the overall average? | Flights 101, 103, 104 and 106. The average fare is about ₹6,684.62. |
| 13 | Which pilots have more experience than the average? | Kiran Rao and Meera Shah. |
| 14 | Who has made at least one booking? | 6 of the 7 passengers. |
| 15 | Which flights have never been booked? | Flight 107, Delhi to Kolkata. |
| 16 | Who paid a fare above the average ticket price? | Asha Rao and Priya Sen. |
| 17 | Which flight has the most bookings? | Flight 101 with 3 bookings. |
| 18 | Which airlines operate at least one flight? | Air India, Coastal Air and Deccan Wings. |
| 19 | Who booked every Air India flight in the dataset? | Asha Rao and Ravi Kumar each booked flights 101, 102 and 104. |
| 20 | Which airline operates the most flights? | Air India with 3 flights. |

**How query 15 works.** For each flight, MySQL checks whether any booking has the same flight ID. `NOT EXISTS` keeps the flight only when that check finds no match.

```sql
SELECT f.flight_id, f.source, f.destination
FROM Flight f
WHERE NOT EXISTS (
    SELECT 1 FROM Booking b WHERE b.flight_id = f.flight_id
);
```

### 21–25 · Triggers

Pages 22–24 define rules that MySQL applies automatically when a row is inserted or deleted.

| No. | Trigger | When it runs | Rule |
| ---: | --- | --- | --- |
| 21 | `check_seat_before_booking` | Before a booking is inserted | Rejects a full flight, a confirmed booking without a seat, or a selected seat that is unavailable on that flight. |
| 22 | `validate_payment` | Before a payment is inserted | Accepts Cash, Card or UPI. Valid statuses are Paid, Pending, Failed and Refunded. |
| 23 | `calculate_baggage_fee` | Before a bag is inserted | Rejects weights of zero or less. The first 20 kg per bag are free, then each additional kilogram costs ₹250. |
| 24 | `mark_seat_booked` | After a booking is inserted | Marks the assigned seat as booked on the correct flight. |
| 25 | `protect_booked_flight` | Before a flight is deleted | Blocks deletion when the flight has a booking. |

**Baggage example.** A 24 kg bag exceeds the allowance by 4 kg, so the fee is 4 × ₹250 = **₹1,000**. The allowance applies separately to each bag.

**Scope of the triggers.** Changing an existing booking to `Cancelled` does not automatically release its seat. The current seat triggers run on insertion. A cancellation workflow would also need to clear the assignment and update seat availability.

### 26–30 · Stored procedures

Pages 25–27 define reusable reports. After creating the procedures, run any of these calls in the MySQL client.

| No. | Example call | What it returns |
| ---: | --- | --- |
| 26 | `CALL passenger_bookings(1);` | Asha Rao’s 4 bookings with contact details, routes, dates and fares. |
| 27 | `CALL airline_flights(4);` | Hill Air with a flight count of 0. The airline remains in the report because of the left join. |
| 28 | `CALL highest_paid_fare(101);` | Asha Rao paid the highest fare on flight 101 at ₹12,000. |
| 29 | `CALL flight_passengers(107);` | Delhi to Kolkata with 0 distinct passengers. Flight 101 returns 3. |
| 30 | `CALL passenger_trip_details(1);` | 5 rows covering 4 bookings, with payment and baggage details. Booking 201 has two bags. |

## Troubleshooting

| MySQL error | What to check |
| --- | --- |
| `1064` — SQL syntax | If the command starts with a row such as `(205, ...)`, copy the complete statement beginning with `INSERT INTO Booking` and include `VALUES`. Check the spelling of `FOREIGN KEY`. |
| `1824` — Cannot open a referenced table | Run `SELECT DATABASE();` and `SHOW TABLES;`. Create `Passenger`, `Flight` and `Seat` before `Booking`. |
| `1452` — Foreign key check failed | Run `SELECT booking_id FROM Booking ORDER BY booking_id;`. The sample payments and bags reference bookings from 201 to 213. Insert any missing parent records first. |
| `1062` — Duplicate entry | Check whether a previous insert succeeded before running it again. Each booking ID and each assigned seat ID must be unique. |
