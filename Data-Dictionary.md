# Data Dictionary

This page outlines the dataset schema, data types, and field descriptions used to construct the Hotel Revenue Dashboard.

##  Core Dataset Schema

| Field Name | Data Type | Description | Example Value |
| :--- | :--- | :--- | :--- |
| `hotel_type` | Text | Type of hotel property | `Resort Hotel`, `City Hotel` |
| `is_canceled` | Binary | Indicates if the booking was canceled (1) or fulfilled (0) | `0` or `1` |
| `lead_time` | Integer | Number of days between booking date and arrival date | `34` |
| `arrival_date` | Date | Scheduled arrival date of the guests | `2026-07-15` |
| `stays_in_weekend_nights` | Integer | Number of weekend nights (Sat/Sun) the guest stayed | `2` |
| `stays_in_week_nights` | Integer | Number of weekday nights (Mon-Fri) the guest stayed | `5` |
| `adults` / `children` / `babies` | Integer | Number of guests in each age category | `2`, `0`, `0` |
| `meal_plan` | Text | Type of meal package booked | `BB` (Bed & Breakfast), `HB` |
| `market_segment` | Text | Booking distribution channel | `TA/TO` (Travel Agents), `Direct` |
| `adr` | Decimal | Average Daily Rate (revenue earned per occupied room) | `120.50` |
| `required_car_parking_spaces`| Integer | Number of parking spots requested by the guest | `1` |

---

## Calculated Measures (DAX / SQL)
These custom metrics are calculated dynamically within the dashboard layer:

* **Total Revenue:** $$\text{Total Revenue} = \text{Room Revenue} + \text{Ancillary Revenue}$$
* **RevPAR (Revenue Per Available Room):** $$\text{RevPAR} = \frac{\text{Total Room Revenue}}{\text{Total Available Rooms}}$$
* **Occupancy Rate:** $$\text{Occupancy Rate} = \left( \frac{\text{Occupied Rooms}}{\text{Total Available Rooms}} \right) \times 100\%$$