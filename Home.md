Welcome to the OAuth Box wiki!
# Overview
OAuth Box is a web app that's entirely about the process of logging into a web app. It simulates logging in with OAuth 2.0, and describes the process in an article. **If you don't know what OAuth 2.0 is:** it's a way for web apps to use _a separate web app or service_ to sign-in and access protected resources. For example, when you login to Reddit, it has the option to login with your Google account. The point of this project is to replicate that process of logging in using a different service (with OAuth 2.0) and explain the process.

# Plans
* OAuth Box will start off with a simple login simulation that uses email and password for session-based authentication. 
* Next, we'll move OAuth Box towards using tokenized authentication using JWT. 
* Then, we'll implement logging in with a _separate service_ using OAuth 2.0. This will be done by giving the user a "Login in using [fake website]" button. It'll pop-up a login page for the other website, then the user can login with the separate service.
* Once we've done that, then we should have a pretty good understanding of OAuth 2.0. We can create a few pages that talks about how it works with diagrams, graphics, animations, etc.