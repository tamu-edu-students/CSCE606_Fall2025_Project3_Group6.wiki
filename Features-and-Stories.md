# Cinematico — Full User Stories Document
All stories follow: **Story Points**, **Description**, **Acceptance Criteria (G/W/T)**.

## Table of Contents

### [1. Authentication & Profiles (15 points)](#1-authentication--profiles-1)
- [User Signup (3 pts)](#user-signup)
- [User Login/Logout (2 pts)](#user-loginlogout)
- [Edit Profile (2 pts)](#edit-profile)
- [Profile Visibility Settings (3 pts)](#profile-visibility-settings)
- [View Public Profile (2 pts)](#view-public-profile)
- [Set Favorite Movies (3 pts)](#set-favorite-movies)

### [2. Movie Search & Metadata (13 points)](#2-movie-search--metadata-1)
- [Search Movies (3 pts)](#search-movies)
- [View Movie Details (2 pts)](#view-movie-details)
- [See Similar Movies (3 pts)](#see-similar-movies)
- [Filter Search Results (3 pts)](#filter-search-results)
- [Sort Search Results (2 pts)](#sort-search-results)

### [3. Watchlist & Watched Log (20 points)](#3-watchlist--watched-log-1)
- [Add to Watchlist (2 pts)](#add-to-watchlist)
- [Remove from Watchlist (1 pt)](#remove-from-watchlist)
- [Log Watched Movie (3 pts)](#log-watched-movie)
- [Edit/Delete Log (3 pts)](#editdelete-log)
- [Tag Logged Movies (3 pts)](#tag-logged-movies)
- [Filter Watch History (2 pts)](#filter-watch-history)
- [Import Watch History (5 pts)](#import-watch-history)
- [Mark Rewatch (1 pt)](#mark-rewatch)

### [4. Reviews & Voting (14 points)](#4-reviews--voting-1)
- [Create, Edit, and Delete Reviews (3 pts)](#create-edit-and-delete-reviews)
- [Vote on Reviews (3 pts)](#vote-on-reviews)
- [Sort Reviews (2 pts)](#sort-reviews)
- [Report Review (2 pts)](#report-review)
- [View My Reviews List (2 pts)](#view-my-reviews-list)
- [Show Review Stats (2 pts)](#show-review-stats)

### [5. Stats Dashboard](#5-stats-dashboard-1)
- [Stats Overview (5 pts)](#stats-overview)
- [Top Contributors (3 pts)](#top-contributors)
- [Trend Charts (5 pts)](#trend-charts)
- [Heatmap Activity (2 pts)](#heatmap-activity)

### [6. Recommendations & Discovery](#6-recommendations--discovery-1)
- [Personalized Recommendations (5 pts)](#personalized-recommendations)
- [Trending Movies (3 pts)](#trending-movies)
- [Unwatched High-Rated Movies (3 pts)](#unwatched-high-rated-movies)

### [7. Social & Community](#7-social--community-1)
- [Follow Users (3 pts)](#follow-users)
- [Activity Feed (5 pts)](#activity-feed)
- [Create Movie List (3 pts)](#create-movie-list)
- [View Public Lists (1 pt)](#view-public-lists)

### [8. Notifications](#8-notifications-1)
- [Unified Notification System (3 pts)](#unified-notification-system)
- [Mark Notifications as Read (2 pts)](#mark-notifications-as-read)
- [Configure Email Notifications (3 pts)](#configure-email-notifications)

### [9. Admin Dashboard](#9-admin-dashboard-1)
- [Manage Reported Reviews (3 pts)](#manage-reported-reviews)
- [Manage Users (Ban/Unban) (3 pts)](#manage-users-banunban)

### [10. Gamification & Achievements](#10-gamification--achievements-1)
- [Earn XP (3 pts)](#earn-xp)
- [Unlock Achievements (5 pts)](#unlock-achievements)
- [View Achievements Page (2 pts)](#view-achievements-page)

---

# 1. Authentication & Profiles

---

## User Signup

**Story Points:** 3  
**Description:** As a user, I want to create an account so I can track my movies.

### Acceptance Criteria

* Given I am on the signup page, when I enter valid information, then my account is created.
* Given I enter invalid information, when I submit the form, then I see validation errors.
* Given my account is created, when the process completes, then I am logged in automatically.

---

## User Login/Logout  

**Story Points:** 2
**Description:** As a user, I want to securely log in and log out.

### Acceptance Criteria

* Given I have valid credentials, when I log in, then I gain access to my account.
* Given I click logout, when the action processes, then my session ends.
* Given I enter invalid credentials, when I attempt login, then I see an error message.

---

## Edit Profile

**Story Points:** 2  
**Description:** As a user, I want to edit my profile to update my account information.

### Acceptance Criteria

* Given I am logged in, when I submit updated profile info, then changes are saved.
* Given I enter invalid information, when I save, then I receive an appropriate error.
* Given I refresh my profile page, when data loads, then updated info is displayed.

---

## Profile Visibility Settings

**Story Points:** 3  
**Description:** As a user, I want to set my profile to public or private so I can control visibility.

### Acceptance Criteria

* Given I toggle visibility and save, when the update applies, then my setting is stored.
* Given my profile is private, when a visitor views it, then they see a restricted message.
* Given my profile is public, when a visitor views it, then stats and lists are shown.

---

## View Public Profile

**Story Points:** 2  
**Description:** As a visitor, I want to view public profiles so I can see others' activity.

### Acceptance Criteria

* Given a profile is public, when I visit the page, then I can access their info.
* Given a user has reviews or favorites, when I view their page, then this content is shown.
* Given a profile is private, when I attempt to view it, then I see a restricted-access message.

---

## Set Favorite Movies

**Story Points:** 3  
**Description:** As a user, I want to mark movies as favorites so I can showcase them on my profile.

### Acceptance Criteria

* Given I click "Add to Favorites," when the action completes, then the movie is added.
* Given a movie is already a favorite, when I toggle the action off, then it's removed.
* Given I load my profile, when the favorites section loads, then my selected movies appear.

---

# 2. Movie Search & Metadata

---

## Search Movies

**Story Points:** 3  
**Description:** As a user, I want to search movies by title so I can find what I’m looking for.

### Acceptance Criteria

* Given I enter a query, when I submit it, then TMDb results appear.
* Given I submit an empty query, when processed, then I see a prompt to type something.
* Given TMDb rate limits occur, when I search, then cached results are displayed.

---

## View Movie Details

**Story Points:** 2  
**Description:** As a user, I want to view detailed information for a movie.

### Acceptance Criteria

* Given I open a movie page, when it loads, then poster, metadata, cast, and genres appear.
* Given metadata is missing, when the page loads, then placeholders appear instead.
* Given movie details were cached, when I return, then cached data loads instantly.

---

## See Similar Movies

**Story Points:** 3  
**Description:** As a user, I want to see similar movies so I can discover related films.

### Acceptance Criteria

* Given I scroll to the similar movies section, when data loads, then recommended titles appear.
* Given the TMDb API fails, when loading the section, then I see an error placeholder.
* Given the similar movies load, when I click one, then I’m taken to its details page.

---

## Filter Search Results

**Story Points:** 3  
**Description:** As a user, I want to filter search results by genre or decade.

### Acceptance Criteria

* Given I apply filters, when results load, then only matching movies appear.
* Given multiple filters are set, when applied, then the intersection of filters is shown.
* Given I clear all filters, when refreshed, then full search results return.

---

## Sort Search Results

**Story Points:** 2  
**Description:** As a user, I want to sort results by popularity or rating.

### Acceptance Criteria

* Given I choose a sort option, when it applies, then the order of results updates.
* Given I toggle between sort types, when applied, then results reorder each time.
* Given no results exist, when I sort, then the empty state remains unchanged.

---

# 3. Watchlist & Watched Log

---

## Add to Watchlist

**Story Points:** 2  
**Description:** As a user, I want to add movies to my watchlist to save them for later.

### Acceptance Criteria

* Given I click "Add to Watchlist," when the action completes, then the movie is saved.
* Given a movie is already saved, when I click again, then nothing duplicates.
* Given I open my watchlist, when items load, then all saved movies appear.

---

## Remove from Watchlist

**Story Points:** 1  
**Description:** As a user, I want to remove movies from my watchlist.

### Acceptance Criteria

* Given a movie is in my watchlist, when I click "Remove," then it disappears.
* Given I refresh the watchlist page, when it loads, then removed movies stay gone.
* Given I click undo after removing, when applied, then the movie reappears.

---

## Log Watched Movie

**Story Points:** 3  
**Description:** As a user, I want to log when I watch a movie with date and rating.

### Acceptance Criteria

* Given I submit a filled form, when valid, then a log entry is created.
* Given I omit required fields, when I submit, then validation errors appear.
* Given I create a log, when stats refresh, then new metrics update.

---

## Edit/Delete Log

**Story Points:** 3  
**Description:** As a user, I want to edit or delete my watch logs.

### Acceptance Criteria

* Given I edit a log, when I save changes, then the update persists.
* Given I delete a log, when I confirm, then it is removed.
* Given logs change, when stats load, then they reflect the changes.

---

## Tag Logged Movies

**Story Points:** 3  
**Description:** As a user, I want to tag my logged movies for organization.

### Acceptance Criteria

* Given I add tags, when saved, then tags appear under the movie entry.
* Given I remove a tag, when saved, then it disappears.
* Given tags exist, when I filter logs by tag, then only matching entries appear.

---

## Filter Watch History

**Story Points:** 2  
**Description:** As a user, I want to filter my watch history by year, rating, or tag.

### Acceptance Criteria

* Given I apply filters, when I hit "Apply," then the matching logs appear.
* Given I clear filters, when I refresh, then all logs appear.
* Given no logs match, when filtered, then an empty-state message displays.

---

## Import Watch History

**Story Points:** 5  
**Description:** As a user, I want to import my watch history from a Letterboxd CSV file.

### Acceptance Criteria

* Given I upload a valid CSV, when processed, then logs are created.
* Given invalid rows exist, when processed, then they are skipped and logged.
* Given the import completes, when I view logs, then all valid rows appear.

---

## Mark Rewatch

**Story Points:** 1  
**Description:** As a user, I want to mark rewatches separately.

### Acceptance Criteria

* Given I click "Mark as Rewatch," when the action completes, then the count increments.
* Given rewatches exist, when stats load, then they appear in “Rewatch Count.”
* Given I undo a rewatch, when saved, then the count decreases.

---

# 4. Reviews & Voting

---

## Create, Edit, and Delete Reviews

**Story Points:** 3  
**Description:** As a user, I want to create, edit, and delete reviews so that I can express and update my thoughts about movies.

### Acceptance Criteria

* Given I submit a valid review, when the review is processed, then it is displayed under the movie.
* Given I edit a review, when I save my changes, then the updated text replaces the previous version.
* Given I delete a review, when I confirm deletion, then it is removed from the movie page.
* Given I revisit the movie page, when reviews load, then my current list of reviews is shown accurately.

---

## Vote on Reviews

**Story Points:** 3  
**Description:** As a user, I want to upvote or downvote reviews so I can express agreement or disagreement.

### Acceptance Criteria

* Given I click upvote, when it is processed, then the review score increases by 1.
* Given I click downvote, when it is processed, then the score decreases by 1.
* Given I change my vote, when the action is applied, then the score updates correctly.

---

## Sort Reviews

**Story Points:** 2  
**Description:** As a user, I want to sort reviews by recency or score.

### Acceptance Criteria

* Given I select “Top,” when sorting applies, then reviews appear in descending score order.
* Given I select “Newest,” when sorting applies, then reviews appear in chronological order.
* Given I toggle between sort modes, when the page updates, then the list reorders correctly.

---

## Report Review

**Story Points:** 2  
**Description:** As a user, I want to report inappropriate reviews so moderators can handle them.

### Acceptance Criteria

* Given I click “Report,” when I confirm the action, then the review is added to the moderation queue.
* Given a review has already been reported, when I attempt to report it again, then I am informed it is already flagged.
* Given I am an admin, when I view the moderation queue, then reported reviews appear there.

---

## View My Reviews List

**Story Points:** 2  
**Description:** As a user, I want to see a list of all reviews I have written.

### Acceptance Criteria

* Given I visit my reviews page, when data loads, then all my reviews appear.
* Given I have no reviews, when I visit the page, then an empty-state message is displayed.
* Given I edit or delete a review, when I return to this page, then the list reflects the changes.

---

## Show Review Stats

**Story Points:** 2  
**Description:** As a user, I want each review to display vote counts and basic statistics.

### Acceptance Criteria

* Given I open the reviews section, when reviews load, then each shows its vote count.
* Given a review has no votes, when displayed, then the vote count shows zero.
* Given I sort by score, when applied, then the highest-rated reviews appear first.

---

# 5. Stats Dashboard

---

## Stats Overview

**Story Points:** 5  
**Description:** As a user, I want a summary of key stats such as total movies watched, total hours, rewatches, and genre breakdown.

### Acceptance Criteria

* Given I have logged movies, when I visit the stats page, then all overview metrics appear.
* Given I have no logged movies, when I visit the stats page, then an empty-state message appears.
* Given I add a new log entry, when I refresh stats, then the totals update accordingly.

---

## Top Contributors

**Story Points:** 3  
**Description:** As a user, I want to see which genres, directors, and actors I watch the most.

### Acceptance Criteria

* Given I have logged movies, when stats load, then the top three genres are displayed.
* Given sufficient metadata exists, when stats load, then my most-watched directors and actors appear.
* Given I click “View All,” when the list opens, then I see a full ranked list.

---

## Trend Charts

**Story Points:** 5  
**Description:** As a user, I want to see charts showing my watching and rating trends over time.

### Acceptance Criteria

* Given enough log data exists, when the charts load, then rating and activity trends are shown.
* Given insufficient data exists, when charts load, then a placeholder or empty chart appears.
* Given I add new logs, when charts refresh, then the trend lines update.

---

## Heatmap Activity

**Story Points:** 2  
**Description:** As a user, I want a heatmap showing which days I watch movies.

### Acceptance Criteria

* Given logs exist, when the heatmap loads, then active days are highlighted.
* Given no logs exist, when the heatmap loads, then the grid appears empty.
* Given I add a new log, when I refresh stats, then the corresponding day is highlighted.

---

# 6. Recommendations & Discovery

---

## Personalized Recommendations

**Story Points:** 5  
**Description:** As a user, I want personalized movie recommendations based on my history.

### Acceptance Criteria

* Given I have logged movies, when I visit recommendations, then tailored suggestions appear.
* Given I have no logged movies, when I visit recommendations, then I am prompted to log movies.
* Given recommendations appear, when I click one, then I am taken to its detail page.

---

## Trending Movies

**Story Points:** 3  
**Description:** As a user, I want to see trending movies based on TMDb.

### Acceptance Criteria

* Given I open the trending page, when the API returns results, then trending movies appear.
* Given the TMDb API fails, when I visit the trending page, then cached results or fallback UI appears.
* Given trending data changes, when I refresh, then updated results display.

---

## Unwatched High-Rated Movies

**Story Points:** 3  
**Description:** As a user, I want to see high-rated movies I haven’t watched yet.

### Acceptance Criteria

* Given I have logged movies, when the discovery page loads, then unwatched high-rated movies appear.
* Given I have watched all high-rated movies, when the page loads, then an empty-state message appears.
* Given the results appear, when I click a movie, then I am taken to its detail page.

---

# 7. Social & Community

---

## Follow Users

**Story Points:** 3  
**Description:** As a user, I want to follow and unfollow other users so I can keep track of their activity.

### Acceptance Criteria

* Given I am on a user’s profile, when I click “Follow,” then the user is added to my following list.
* Given I am already following a user, when I click “Unfollow,” then the user is removed.
* Given I refresh my following page, when it loads, then the follow/unfollow state persists.

---

## Activity Feed

**Story Points:** 5  
**Description:** As a user, I want to see activity from people I follow so I can stay updated.

### Acceptance Criteria

* Given I follow users, when I open my feed, then their logs and reviews appear in chronological order.
* Given none of the people I follow have activity, when I open the feed, then I see an empty-state message.
* Given new activity occurs, when I refresh, then the new entries appear at the top.

---

## Create Movie List

**Story Points:** 3  
**Description:** As a user, I want to create curated movie lists such as favorites, top 10s, or themed collections.

### Acceptance Criteria

* Given I create a list and add movies, when I save, then the list appears on my profile.
* Given I edit a list, when I save changes, then the updated list is displayed.
* Given I delete a list, when I confirm deletion, then it is removed.

---

## View Public Lists

**Story Points:** 1  
**Description:** As a visitor, I want to view public user-created lists so I can explore curated movies.

### Acceptance Criteria

* Given a list is public, when I visit the user’s profile, then the list is displayed.
* Given a list is empty, when I view it, then an empty-state message appears.
* Given I click a movie in the list, when selected, then I am taken to its detail page.

---

# 8. Notifications

---

## Unified Notification System

**Story Points:** 3  
**Description:** As a user, I want to receive notifications for new followers, review votes, and followed user activity.

### Acceptance Criteria

* Given a triggering event occurs (new follower, vote, activity), when processed, then an in-app notification is created.
* Given multiple notifications exist, when I open the notifications panel, then they appear in chronological order.
* Given I click a notification, when the link opens, then I am taken to the relevant page (profile, review, movie).

---

## Mark Notifications as Read

**Story Points:** 2  
**Description:** As a user, I want to mark notifications as read so I can manage my inbox.

### Acceptance Criteria

* Given I have unread notifications, when I click one, then it is marked as read.
* Given I mark all as read, when processed, then all notifications become read.
* Given I refresh the page, when it loads, then read status is preserved.

---

## Configure Email Notifications

**Story Points:** 3  
**Description:** As a user, I want to configure email notifications for each type so I only receive relevant email alerts.

### Acceptance Criteria

* Given I change my email notification settings, when I save, then my preferences are stored.
* Given a notification is triggered, when email notifications for that type are enabled, then I receive an email.
* Given notifications are disabled for that type, when triggered, then no email is sent.

---

# 9. Admin Dashboard

---

## Manage Reported Reviews

**Story Points:** 3  
**Description:** As an admin, I want to view and moderate reported reviews so inappropriate content can be removed.

### Acceptance Criteria

* Given reviews have been reported, when I open the admin dashboard, then they appear in a moderation list.
* Given I approve a review, when I confirm the action, then the review is removed from the report queue.
* Given I delete a review, when I confirm deletion, then the review is permanently removed.

---

## Manage Users (Ban/Unban)

**Story Points:** 3  
**Description:** As an admin, I want to ban or unban users to restrict abuse or misuse of the platform.

### Acceptance Criteria

* Given the admin dashboard loads, when I view the user list, then each user is listed with their status.
* Given I ban a user, when the action completes, then their account is deactivated.
* Given a user is banned, when I unban them, then their account becomes active again.

---

# 10. Gamification & Achievements

---

## Earn XP

**Story Points:** 3  
**Description:** As a user, I want to earn XP for actions like logging movies and receiving upvotes so the platform feels rewarding.

### Acceptance Criteria

* Given I log a movie, when saved, then I receive XP.
* Given someone upvotes my review, when the vote processes, then I earn XP.
* Given I reach a threshold, when XP recalculates, then my level or progress updates.

---

## Unlock Achievements

**Story Points:** 5  
**Description:** As a user, I want to unlock achievements for reaching milestones so I can track my accomplishments.

### Acceptance Criteria

* Given I reach a milestone, when the system detects it, then I unlock an achievement badge.
* Given I unlock a badge, when I view my profile, then it is displayed in the achievements section.
* Given multiple badges are unlocked, when I visit the achievements page, then all earned badges appear.

---

## View Achievements Page

**Story Points:** 2  
**Description:** As a user, I want a dedicated achievements page so I can see all badges I have earned.

### Acceptance Criteria

* Given I have earned achievements, when I visit the achievements page, then all badges are displayed.
* Given I have no achievements, when I visit the page, then I see an empty-state message.
* Given I earn a new badge, when I refresh the page, then the new badge appears.

---
