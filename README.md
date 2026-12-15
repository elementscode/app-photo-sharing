![Photo Sharing: The photos from the people a member follows, newest first, each with its likes and comments.](.github/photo-sharing.png)

# Photo Sharing

An open source photo sharing app for a community of photographers, with profiles, a home feed, likes and comments, and notifications. Use the photo sharing app as it is, or ask an AI agent such as Claude Code for each change your community needs.

**[Run the photo sharing app on your machine](https://elements.dev/apps/photo-sharing)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Home feed.** The home feed shows the newest photos from the people a member follows and from the member. More photos load as the member scrolls.
- **Profiles.** Each member has a profile page with a photo, a bio, a grid of posts, and counts of posts, followers and following. A member edits the profile photo, name and bio.
- **Follows.** A member follows and unfollows other members from their profile pages.
- **Likes and comments.** A member likes a photo and writes comments on it. The like and comment counts change on the screens of everyone looking at the photo.
- **Notifications.** A bell in the header shows the number of unread notifications for new followers, likes and comments. The notifications page lists each one with the photo it is about.
- **Photo uploads.** A member uploads a JPEG, PNG, GIF or WebP photo of up to 8 MB with a caption. The explore page shows the most liked and commented photos from the last two weeks.

## Elements

You continue building the photo sharing app with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This photo sharing app is built with these parts of Elements:

- **Live tables.** The home feed, the explore page, the profile grids, the comment thread and the notifications list load rows from the database and update when rows change.
- **Channels.** The like and comment counts on a photo change on every open screen showing that photo.
- **Sign-in and sessions.** Members sign in with an email address or a username, create an account on the sign-up page, and sign out from their profile page.
- **RPC functions.** The browser calls server functions directly to like a photo, follow a member, publish a post and delete a post.
- **File uploads.** Photos and profile pictures upload as files, and the server checks the type and size of each one.
- **Migrations.** SQL files define the tables and the sample members and photos, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
