# vehicle-rental-system
A platform for users to rent a vehicle for whatever the reason

## Front-End Plan
- Clear hero section with a nice smooth image/video with clear text headings
- Header section with dynamic routes after successful log-in session and two buttons
- Using blazer for the frontend, with css for styling
- A search bar component to search vehicles in one-go
- A 4-col grid to list the vehicles and a  filter component on the left
- Simple footer component
- Each card component is clickable and redirect to specific vechicle details page along with the booking inquiry form with prefetched details
- Confirmation email with success booking with reference
- Dedicated My Bookings tab on the navbar
- Login/Signup pages with easy navigation

## Back-End Plan
- Clean module-driven architecture
- API versioning /api/v1/{{api_name}}
- Seeding 10-15 vehicles to SSMS using queries and migrations

## APIs
- /api/v1/login
- /api/v1/signup
- /api/v1/health
- /api/v1/vehicles
- /api/v1/vehicles/{{id}}
- /api/v1/bookings
