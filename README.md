# ARIN121-Assignment3-TravelPlanner
An AI travel planning assistant built in Google AI Studio for ARIN 121. Its system instructions are in system-prompt.md.

## What it can do
- Plan a trip: collects the destination, trip length, where you are travelling from, and your budget, confirms a summary, then builds a day-by-day itinerary with estimated activity costs. It warns you if the plan goes over budget and marks any detail it assumed as "(assumed)".
- Find a destination (new in Assignment 3): asks what experience you want, such as the culture and weather you prefer, collects your budget, trip length, starting point, and number of travellers, then suggests up to three destinations. It asks whether they suit you and updates the suggestions until you choose one.

## How to use it
When you start a conversation, the planner shows a menu with both activities. Reply with the number (1 or 2), the activity name, or describe what you want in your own words. You can switch activities at any time by asking, and the planner keeps the details you already gave.

## Limitations
The planner cannot check live prices, weather, or availability, or make bookings. Its costs are estimates.
