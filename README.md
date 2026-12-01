# Dear Diary

A simple online diary web app. Write entries, pick a mood and a theme, and choose who can see each one: private, link-only or public.

**Live:** https://realpiyush.xyz/Diary/

## Features
- Sign in with Google or email (email must be verified)
- Moods, themes, paper styles and handwriting fonts
- Page-flip for long entries, sounds and PDF export
- Private, link-only and public entries, with a share link
- Entries written as a guest move to your account after sign in
- Delete my account: removes your login and all your entries
- Feedback form and a privacy notice inside the app

## Built with
- HTML, CSS and JavaScript (single file)
- Firebase Authentication
- Cloud Firestore with security rules
- GitHub Pages

## How privacy works
Access is controlled by Firestore security rules on the server. Only the owner can read, edit or delete a private entry, and emails must be verified to create entries. Link-only entries use long random IDs. Entries are not end-to-end encrypted, so the person running the database can technically open them.

## About this project
I planned the features, set up Firebase, hosting and the domain, tested it and fixed bugs. The code was written with AI help.

## Contact
contact@realpiyush.me
