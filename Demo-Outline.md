1. Intro
- Driver pov: moving story
  - over guestimating rental car/truck space
  - half-empty U-haul
- Sender pov:
  - need to ship musical equipment to SF

2. Demo


3. War Stories
  - scoping 1st iteration app vs logistical considerations of shipping (volume shapes visualization): we needed to focus on Caravan's core service: connecting two people-- a driver and a sender.
  - Grant: Google maps to plot the directions and then be able to search for all parcels along the way by checking the geocoded Longitude and Latitude. What we were able to do: use Google places API and javascript to autocomplete addresses and then geocode them. Then origin and destination are searched against all latitudes and longitudes in the database to find those within a radius of 15 miles.
