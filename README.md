# Walking trip planner

**ECE 30864 · Purdue University · Spring 2026**

A Flask application combines walking directions with restaurant search. A single form collects the starting point and destination. The results page displays walking directions with distances and lists restaurants near the destination. Both tables can be downloaded as a CSV file.

## Course policy

ECE 30864 course policy prohibits public release of the source code for the assignments featured here. The code and related solutions remain in private repositories. This public repository contains only the project overview, an offline replay and a still image.

[Watch the offline replay](walking-trip.gif) · [View the still image](walking-trip.png) · [Project portfolio](https://jingboyue.com/projects/#ece-30864)

![A schematic walk from Union Station to Market Square alongside the Flask interface, restaurant results, example itinerary and CSV export](walking-trip.gif)

The replay pairs excerpts from the original interface with a route diagram drawn for this presentation. The application ran locally with simulated Google Maps and Gemini responses. The locations, ratings, review snippets and images are examples.

## From a walking route to an arrival time

The application requests walking directions from Google Maps and adds the duration of the route to the departure timestamp supplied by the browser. In the example, three segments cover 900 m. A 12-minute walk starting at 5:30 PM gives an estimated arrival of 5:42 PM.

## Finding places to eat

The application geocodes the destination and queries Google Places for restaurants. It filters results by operating status, rating and review count. The final version (Lab 12) searches within 1 km and displays up to three restaurant photos. The replay uses numbered test images to illustrate how the interface matches each image to a restaurant.

## Planning an evening

The earlier version (Prelab 12) requests two itinerary formats from Gemini. A text prompt uses the route endpoints and restaurant names. A second prompt includes review excerpts and requests a JSON itinerary with activities, durations and notes for each stop. The interface renders those fields as a list.

The itinerary segment shows Prelab 12. Lab 12 leaves itinerary generation off by default. The CSV export in both versions contains directions, distances, restaurant names and ratings.

## Related coursework

Separate exercises covered Flask and SQLite applications, SQL joins and triggers, SQLAlchemy, and automated tests with pytest and GitHub Actions. A separate Flask application was packaged with Docker and deployed to Google Cloud Run.
