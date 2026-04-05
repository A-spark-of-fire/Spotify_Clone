# Spotify Web Clone - Frontend Layout

A responsive and interactive frontend clone of the Spotify Web application, built entirely with modern HTML, CSS, and vanilla JavaScript. This project focuses on replicating the core user interface, layout structure, and fundamental interactive elements of the popular music streaming platform.

## 🚀 Features

*   **Responsive Layout:** Utilizes CSS Grid and Flexbox to create the classic three-panel layout (Sidebar, Main View, Player Bar).
*   **Dynamic Home Page:** Features multiple categorized song sections (Bollywood, Punjabi, Pop, etc.) with horizontal scrolling layouts and hover effects.
*   **Your Library Page:** A dedicated library page with interactive category filter pills (Playlists, Podcasts, Artists, Albums) and custom gradients.
*   **Real-time Search Functionality:** A fully functional search overlay built with vanilla JavaScript that filters through a mock database of songs in real-time as the user types.
*   **Sticky Player Bar:** A persistent bottom player bar with mock controls and a progress bar that stays in place while scrolling.
*   **Modern Styling:** Custom CSS variables for easy theming, clean typography, and high-quality placeholder imagery from Unsplash and Pixabay.

## 🛠️ Technologies Used

*   **HTML5:** Semantic markup for structuring the web pages.
*   **CSS3:** Styling, custom properties (variables), Flexbox, CSS Grid, gradients, and hover transitions.
*   **Vanilla JavaScript:** DOM manipulation, event handling, and array filtering for the search functionality.

## 📁 File Structure

While this project can be built as a Single Page Application (SPA), it is currently structured with individual HTML files for routing:

*   `Spotify_Home.html`: The main dashboard featuring various music categories.
*   `Spotify_Library.html`: The user's personalized library view.
*   *(Note: The Search feature is implemented as an interactive overlay on the existing pages rather than a separate page).*

## 💻 How to Run the Project

Since this project uses basic HTML, CSS, and JavaScript without any build tools or dependencies, running it is incredibly simple:

1.  **Clone or Download** the repository to your local machine.
2.  Navigate to the project folder.
3.  Double-click on `Spotify_Home.html` or `Spotify_Library.html` to open it in your default web browser.
4.  Click the "Search" button in the sidebar to test the real-time JavaScript search functionality!

## 🔮 Future Improvements

This is a foundational frontend layout. Future enhancements could include:

*   **Responsiveness:** Adding media queries to collapse the sidebar and adjust grids for mobile and tablet screens.
*   **Audio Playback:** Integrating the HTML5 `<audio>` API to actually play music samples.
*   **React/Framework Migration:** Componentizing the layout using a framework like React or Vue.js for better state management.
*   **API Integration:** Fetching real music data using the official Spotify Web API instead of a mock database.

---
*Disclaimer: This is a frontend clone built for educational purposes. It is not affiliated with or endorsed by Spotify.*
