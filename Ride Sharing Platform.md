Rideshare Platform Data Modeling for Driver & Rider Insights
MEDIUM
Company
Topics
A rideshare company wants to build a comprehensive backend system to store and analyze rides, driver performance, and rider behavior. Your task is to design a normalized relational schema to support business analytics and operational reporting.

Your data model should support:
A driver may own multiple vehicles over time. How will you track vehicle history?
Riders can schedule rides in advance or request on-demand.

Track trip start time, end time, duration, distance, and pricing (base + surge + discounts).

Multiple promotions/discounts may be applied to a single trip.

Users (riders or drivers) can rate each other after the trip.

Include GPS coordinates for pickup and dropoff—how would you store them efficiently?

Model cancellation events: Was it cancelled by driver, rider, or system timeout?

Questions your schema should answer:
What are the top-rated drivers by city and vehicle type?

What is the average wait time between ride request and ride start by area?

Which areas have the most trip cancellations and why?