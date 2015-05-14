1. Intro
- Driver pov: moving story
  - over guestimating rental car/truck space
  - half-empty U-haul
- Sender pov:
  - need to ship musical equipment to SF

2. Demo

 introduce the team


3. War Stories
  - scoping 1st iteration app vs logistical considerations of shipping (volume shapes visualization): we needed to focus on Caravan's core service: connecting two people-- a driver and a sender.
  - Vinh: "We really struggled with our project's scope. We started with an enormous feature list-- everything from data visualization for showing the size and shape of volume to a credit card payment system. Eventually, given our time constraints, we realized many of these wonderful-to-have features needed to be pared away. We focused on the core idea of our product: connecting a shipper and a driver."
  - Grant: One of these features was the Google maps API: we wanted to plot the directions from your origin to destination and then be able to search for all parcels along the way. We realized what we really needed was latitude and longitude data, and we used the Google Geocoder API to get this. We ended up using the Google places API and javascript to autocomplete addresses, populate the addresses in the database, and then geocode them. To compare trip routes and parcel origin/destination, we pared down our search to only the endpoints (not points along the way) and searched against the latitudes and longitudes in the database to find those within a radius of 15 miles.
