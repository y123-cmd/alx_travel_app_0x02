🌍 ALX Travel Service – 0x00

A backend system designed for managing travel properties, guest bookings, and reviews.
Built as part of the ALX Backend specialization, this project demonstrates database modeling, API serialization, and data seeding.

🚀 Core Highlights

🔹 Property Listings

Add and manage travel destinations with details such as title, location, price, and description.

🔹 Bookings

Guests can place reservations, track status, and define check-in/check-out periods.

🔹 Reviews

After a booking is completed, guests may leave feedback and rate their stay.

🔹 Database Seeder

Includes a Django management command for generating sample users, listings, and bookings for testing.

🏗️ Architecture Overview
Data Models

Listing

Linked to a host (user)

Fields: title, description, location, price_per_night, timestamps

Booking

Connected to a specific listing & guest

Fields: check_in, check_out, status

Review

One-to-one with a booking

Fields: rating, comment, reviewer

🔌 Serializers

ListingSerializer → Exposes all listing attributes

BookingSerializer → Handles booking details and status

ReviewSerializer → Publishes review data
