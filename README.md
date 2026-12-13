SCREENX — Curated Cinema & Movie Discovery Platform

SCREENX is a responsive, dark-themed movie discovery web application built with HTML5, CSS3, Vanilla JavaScript, and the TMDB (The Movie Database) API. Designed with a luxury cinema aesthetic, it enables users to browse trending releases, filter films by language and genre, view detailed cast and crew insights, and manage personal Watchlist and Wishlist collections seamlessly in the browser.


 🔗 Live Demo

Live Site: `https://krithika2622.github.io/screenx-movie-discovery/`
Repository: `https://github.com/krithika2622/screenx-movie-discovery`



Cinematic Hero Spotlight:Dynamic featured movie banner displaying ratings, release year, genres, synopsis, and quick-access movie details.
Interactive Trending Carousel: Smooth horizontal scrolling with floating navigation arrows for browsing weekly spotlight films.
Smart Search & Instant Suggestions: Real-time navbar search with dropdown suggestions and one-click clear functionality.
Multi-Level Filtering & Sorting:
Language Filters: Switch between *All Languages*, *Tamil Cinema*, and *Hollywood / English*.
Genre Filters: Filter across *Action, Sci-Fi, Drama, Thriller, Horror, Mystery,* and *Animation*.
Sorting Options: Sort results by *Most Popular, Highest Rated, Newest Releases,* or *Oldest Classics*.
Rich Movie Details Modal: Displays high-resolution posters, backdrop banners, runtime, synopsis, director and top cast credits, plus similar movie recommendations.
Separate Watchlist & Wishlist Management:
My Watchlist: Save movies you plan to watch next with live navbar badge counters and bulk clear support.
My Wishlist (Saved Favorites):Toggle the heart icon on any film to save or remove favorites, persisted automatically via `localStorage`.
Guest & Member Profile Session:Quick display-name customization (`Guest` mode or custom member name) with persistent session state.
Fully Responsive Layout: Optimized across desktop, tablet, and mobile viewports with an adaptive grid layout and collapsible mobile navigation.

 Tech Stack

| Category | Technologies Used |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (Custom Properties, Flexbox, CSS Grid), Vanilla JavaScript (ES6+) |
| **API & Data** | TMDB API v3 (`fetch` / async-await) |
| **Storage** | Browser `localStorage` (Watchlist, Wishlist & User Profile persistence) |
| **Icons & Fonts** | Font Awesome 6, Google Fonts (*Cinzel* & *Plus Jakarta Sans*) |
| **Hosting** | GitHub Pages |

---

 Project Structure

```text
screenx-movie-discovery/
├── index.html        # Entry / Landing page
├── home.html         # Main movie discovery & watchlist/wishlist interface
├── style.css         # Cinematic dark theme & responsive styling
├── script.js         # TMDB API integration, filtering, modal & storage logic
└── README.md         # Project documentation
