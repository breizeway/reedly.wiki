**Table of Contents**
- [Sign Up](#sign-up)
- [Log in](#log-in)
- [Demo User](#demo-user)
- [Log Out](#log-out)
- [Feeds](#feeds)
  - [Create Feeds](#create-feeds)
  - [View Feeds](#view-feeds)
  - [Updated or Removing feeds](#updated-or-removing-feeds)
- [Sources](#sources)
  - [Add/Follow Sources](#addfollow-sources)
  - [Viewing Sources](#viewing-sources)
  - [Unfollow Sources](#unfollow-sources)
- [Articles](#articles)
  - [View Artices](#view-artices)
  - [Change Viewing/Reading Options](#change-viewingreading-options)
- [Reads](#reads)
  - [Mark articles as "read"](#mark-articles-as-read)
  - [View read articles](#view-read-articles)

## Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
- When I'm on the `/signup `page:
  - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the sign-up form.
- When I enter invalid data on the sign-up form:
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

## Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
- When I'm on the `/login` page:
  - I would like to be able to enter my email and password on a clearly laid-out form.
  - I would like the website to log me in upon successful completion of the log-in form.
    - So that I can seamlessly access the site's functionality
- When I enter invalid data on the log-in form:
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

## Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
- When I'm on either the `/signup` or `/login` pages:
  - I can click on a `Demo User` button to log me in and allow me access as a normal user.
    - So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
As a logged in user, I want to log out via an easy-to-find log out button on the navigation bar.
- While on any page of the site:
  - I can log out of my account and be redirected to the homepage.
    - So that I can easily log out to keep my information secure.

---

`All user stories after this point assume that the user is logged in.`

`No fuctionality is offered to logged out users.`

---

## Feeds
### Create Feeds
As a user, I want to be able to create new feeds.
- When I'm on the `/` page:
  - So that I can seggregate sources and tailor my news to what I like

### View Feeds
As a user, I want to be able to view all my feeds.
- When I'm on the `/` page:
  - Then I want to be able to view my list of feeds
    - So that I can easily see all feeds I have created
- When I'm on the `/` page and I click on the "feeds" dropdown
  - Then I want to view my sources from that feed
    - So that I may view news from a specific source
    - And so that I can further narrow my reading preferences

### Updated or Removing feeds
As a user, I want to be able to update or delete my feeds, so that I can change the news I view
- When I'm on the `/` page and I choose the edit option on a feed.
  - Then I want to be able to edit and remove my feeds
    - So I can better currate my feeds to match my interests

## Sources
### Add/Follow Sources
As a user, I want to be able to follow sources and add them to my feed(s)
- When I'm on the '/discover' page:
  - I can browse and discover new sources in areas I may be interested it
    - So that I can discover new sources
  - I can search for new sources I am already interested in
    - So that I can add more content to my feeds

### Viewing Sources
As a user, I want to be able to view my sources within each feed.
- When I'm on a `/feeds/:id` page:
  - I can view each source associated with a feed
    - So that I can know which sources are associated with a feed

### Unfollow Sources
As a user, I want to be able to unfollow sources.
- When I'm on a `/feeds/:id` page:
  - I can remove a source I am no longer interested in from a feed
    - So that I will not see content from that source in the future

## Articles
### View Artices
As a user, I want to be able to view articles
- When I'm on the `feeds/:id/:articleId` page:
  - I can view a specific article
    - So that I may learn something new or be entertained by the content

### Change Viewing/Reading Options
As a user, I want to be able to change the way the text in an article is presented to me
- When I'm on the `feeds/:id/:articleId` page:
  - I can modify the layout of the article presented to me
    - So that I can arrange things according to my preferences or accessibility needs

## Reads
### Mark articles as "read"
As a user, I want to be able to mark articles as read.
- When I'm on the `/feed/:id` page:
  - I want to mark articles as read or unread
    - So I can see at a glance which articles are new to me

### View read articles
As a user, I want to be able to view read articles.
- When I'm on the `/read` page:
  - I want to select Read articles
    - So I can review past articles or change Read to Unread in the case of an error on my part marking as read
