📘 Travel App – User Guide
🔹 Overview
This application is a PWA built using Angular and Ionic.

🚀 How to Run the Application
git clone https://github.com/ArturKondratiuk/TravelAppFrontEnd2026
npm install
ionic serve

📱 Features
1. View Tours
Navigate to the main page
Displays a list of available tours
Each tour shows an ID and Title
2. Tour Details
Click on any tour
Opens detailed page
Allows Viewing tour info and Adding/removing from favourites
3. Favourites
Click "Go to Favorites"
Displays saved tours
You can remove tour from favourites and prevents duplicates
4. Location Feature
Click "Get & Save Location"
Grants permission for geolocation
5. Booking a Tour
Fill the booking form: Name, Email, Tour ID, Click "Book Now"

💾 Data Storage
The application stores data locally using Ionic Storage: Favourites list, User location, Booking information
Data persists even after page reload.

🌐 Data Source
Tour data is loaded from an external API using: Angular HttpClient and Observable pattern