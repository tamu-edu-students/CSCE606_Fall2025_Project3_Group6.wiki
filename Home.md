<html>
<body><html><head></head><body>
<h1>🎬 Cinematico — "Made for the endlessly curious cinephile"</h1>
<p><em>A stats-driven social platform for movie lovers.</em></p>
<hr>
<h2>🧱 1. Core Movie &amp; User Management</h2>
<ul>
<li>
<p><strong>User Authentication (Devise)</strong> – Secure signup/login via email or OAuth (Google / GitHub / Trakt).</p>
</li>
<li>
<p><strong>User Profiles</strong> – Public pages with avatar, bio, and key stats (movies watched, average rating, XP).</p>
</li>
<li>
<p><strong>Movie Search (TMDb Integration)</strong> – Search using TMDb API (responses cached locally).</p>
</li>
<li>
<p><strong>Movie Details Page</strong> – Displays title, release year, synopsis, genres, cast, crew, posters, user reviews, and scores.</p>
</li>
<li>
<p><strong>Watchlist</strong> – Add, reorder, and manage movies to watch later.</p>
</li>
<li>
<p><strong>Watched Log</strong> – Log viewed movies with watch date, rating, and optional short review.</p>
</li>
<li>
<p><strong>Ratings System</strong> – 0.5–5 star scale.</p>
</li>
<li>
<p><strong>Tags / Notes</strong> – Add personal tags or short notes per movie.</p>
</li>
<li>
<p><strong>Rewatches</strong> – Track multiple viewings automatically.</p>
</li>
<li>
<p><strong>Import / Export</strong> – Import Letterboxd CSV or Trakt data; export logs.</p>
</li>
<li>
<p><strong>Privacy Settings</strong> – Control visibility of profile, reviews, and stats.</p>
</li>
</ul>
<hr>
<h2>✍️ 2. Reviews &amp; Voting</h2>
<ul>
<li>
<p><strong>User Reviews</strong> – One short review per watched movie.</p>
</li>
<li>
<p><strong>Upvote / Downvote System</strong> – Users can upvote or downvote reviews.</p>
</li>
<li>
<p><strong>Score Display</strong> – Review score = upvotes − downvotes.</p>
</li>
<li>
<p><strong>Sort by Popularity</strong> – Rank reviews by score.</p>
</li>
<li>
<p><strong>No Comments</strong> – Clean, discussion-free review system.</p>
</li>
<li>
<p><strong>Content Reporting</strong> – Flag inappropriate or spammy reviews.</p>
</li>
</ul>
<hr>
<h2>📊 3. Persistent Stats Dashboard</h2>
<p>A live-updating stats page showing analytical insights about the user’s movie history.</p>
<ul>
<li>
<p><strong>Overview Cards</strong> – Movies watched, total runtime, average rating, and rewatches.</p>
</li>
<li>
<p><strong>Genre Breakdown</strong> – Graph showing share per genre.</p>
</li>
<li>
<p><strong>Top Directors &amp; Actors</strong> – Ranked by frequency in watched list.</p>
</li>
<li>
<p><strong>Decade Distribution</strong> – Movies watched per decade.</p>
</li>
<li>
<p><strong>Language Breakdown</strong> – Pie chart of watched languages.</p>
</li>
<li>
<p><strong>Average Rating Over Time</strong> – Monthly/yearly rating trend line.</p>
</li>
<li>
<p><strong>Watch Heatmap</strong> – Calendar visualization of watch frequency.</p>
</li>
<li>
<p><strong>Genre Diversity Score</strong> – Quantifies variety in viewing habits.</p>
</li>
<li>
<p><strong>Longest / Shortest Films</strong> – Highlights runtime extremes.</p>
</li>
<li>
<p><strong>Rewatch Ratio</strong> – New vs. rewatched titles.</p>
</li>
</ul>
<hr>
<h2>🔮 4. Discovery &amp; Recommendations</h2>
<ul>
<li>
<p><strong>Personalized Recommendations</strong> – Based on genres, directors, and highly rated movies.</p>
</li>
<li>
<p><strong>Similar Movies (TMDb)</strong> – “If you liked X, you’ll like Y.”</p>
</li>
<li>
<p><strong>Hidden Gems</strong> – High-rating, low-popularity films within top genres.</p>
</li>
<li>
<p><strong>Trending Titles</strong> – Weekly trending movies (cached).</p>
</li>
<li>
<p><strong>Movies You Missed</strong> – Unwatched but highly rated titles.</p>
</li>
<li>
<p><strong>Streaming Info (JustWatch API)</strong> – Show where movies can be streamed.</p>
</li>
</ul>
<hr>
<h2>🧑‍🤝‍🧑 5. Social Features</h2>
<ul>
<li>
<p><strong>Follow / Unfollow Users</strong> – Build your personal movie network.</p>
</li>
<li>
<p><strong>Activity Feed</strong> – Displays friends’ watches, ratings, and reviews.</p>
</li>
<li>
<p><strong>User Compatibility Score</strong> – Taste similarity percentage between users.</p>
</li>
<li>
<p><strong>Lists</strong> – Custom curated lists (e.g., “Top Sci-Fi of 2025”).</p>
</li>
<li>
<p><strong>Collaborative Lists</strong> – Shared list creation.</p>
</li>
<li>
<p><strong>Leaderboards</strong> – Rank by movies watched, XP, or review score.</p>
</li>
<li>
<p><strong>Badges &amp; Achievements</strong> – Unlock milestones like “100 Movies Logged.”</p>
</li>
</ul>
<hr>
<h2>🔔 6. Notifications</h2>
<p>Real-time and in-app alerts for social and activity events.</p>

Trigger | Example
-- | --
New Follower | @alex started following you.
Review Upvoted / Downvoted | Your review of *Inception* received 3 new upvotes.
New Review by Followed User | @maria reviewed *Blade Runner 2049*.
Watched Movie by Followed User | @chris watched *The Godfather*.
List Shared or Updated | @jane added you to her list *Best of 2025*.
Achievement Unlocked | 🎉 You earned the “Cinephile 100+” badge!
System Alerts | Admin updates or downtime info.


<hr>
<h2>🧭 User Flow Summary</h2>
<ol>
<li>
<p><strong>Login →</strong> View personal stats dashboard.</p>
</li>
<li>
<p><strong>Search or Import →</strong> Fetch movie data (cached).</p>
</li>
<li>
<p><strong>Log a Movie →</strong> Updates stats automatically.</p>
</li>
<li>
<p><strong>Write a Review →</strong> Other users can upvote/downvote.</p>
</li>
<li>
<p><strong>Follow Users →</strong> See their activity and get notifications.</p>
</li>
<li>
<p><strong>Explore Recommendations →</strong> Discover new titles.</p>
</li>
<li>
<p><strong>View Stats Page →</strong> Interactive analytics and insights.</p>
</li>
</ol>
</body>
</html>