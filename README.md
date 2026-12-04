# Overview

My name is David Schmidt and I am to designing a Fishing Tracker App while learning new programming skills and improving current ones. I love to fish and so I figured designing a program that serves me a purpose is a great way to improve my skills. I previously designed this fishing tracker to run from the local browser storage. I mainly did that so I could focus on improving my JavaScript skills. I have never completed a project like this before and so the concept of Web Apps was brand new to me. This program allows the user to log the fish they caught along with some data for each fish. I previously had the express server storing data in catches.json. I had GET, POST, PUT, and DELETE from the server.js file editing the json. In this most recent update. I removed the catches.json file and now the server communicates with google Firebase using Firestore. The data is now stored to cloud. This will allow me to make further updates towards the cloud in the future. I then added a mapping system so that you can view a catch and its details on a map provided througn ArcGIS.

[Software Demo Video] (https://youtu.be/9yT_kBgS02s)

# Development Environment

I developed this project using Visual Studio Code, Node.js, npm, Google Firebase Console, Google Firestore, ArcGIS Online, and GitHub.
The project uses the following technologies:
- JavaScript
- HTML
- CSS
- Node.js
- Express
- Firebase Admin SDK
- Google Cloud Firestore
- ArcGIS Maps SDK for JavaScript
- ArcGIS Online

# Useful Websites

* [Firebase Admin SDK Documentation](https://firebase.google.com/docs/admin/setup)
* [Cloud Firestore Documentation](https://firebase.google.com/docs/firestore)
* [Express.js Documentation](https://expressjs.com/)
* [MDN Fetch API Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
* [ArcGIS Maps SDK for JavaScript](https://developers.arcgis.com/javascript/latest/)
* [ArcGIS Online Documentation](https://doc.arcgis.com/en/arcgis-online/)

# Future Work

- Make the application online so anyone can access it from anywhere
- Add photos to each entry
- Add an account system and allow users to create an account
- Allow users to select a location directly from the map when recording a catch