<div align="center">

# Social Life Tracker

**A mobile app for recording everyday journeys and staying connected with friends.**

![Ionic 3](https://img.shields.io/badge/Ionic-3-3880FF?style=flat-square)
![Angular 5](https://img.shields.io/badge/Angular-5-DD0031?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-Express-417E38?style=flat-square)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-00684A?style=flat-square)

</div>

I built Social Life Tracker during a Distributed Software Systems project practicum at TU Darmstadt. The app brings activity records, places, and friends into one mobile interface. For example, someone can record a bike ride and later revisit its start and end points in their activity history.

## Inside the app

| Feature | What you can explore |
| --- | --- |
| Activity tracking | Record a walk, bike ride, or drive. Each record includes the activity type, start and end times, and locations. |
| Activity history | Browse records by activity type or open the timeline to review past trips. |
| Places and friends | Explore favourite places, find friends, and manage social connections. |
| User accounts | Sign up, sign in, and manage a profile from the mobile client. |

The original design also proposed challenges where friends could complete the same activity for a reward. The [gamification screen](clientBackend/src/pages/gamification/gamification.html) is a placeholder for that idea.

## How a trip becomes a record

When a user starts an activity, the Ionic client sends the activity type and starting location to the Express API. The server creates a record in MongoDB. At the end of the trip, it updates the record with the destination and end time. The client can then retrieve it for the activity history or timeline.

| Component | Where to look |
| --- | --- |
| Mobile screens | [Ionic pages](clientBackend/src/pages/) for activity records, friends, places, and the timeline |
| Client data access | [Angular providers](clientBackend/src/providers/) for location, activity requests, and user settings |
| Server API | [Express activity routes](serverBackend/routes/activities.js) for starting, ending, and retrieving trips |
| Database model | [Mongoose activity model](serverBackend/models/activityModel.js) defining the stored record |

## Local setup

This project uses Ionic 3.9.2, Angular 5.0.3, and Mongoose 4. Use a Node.js and npm environment compatible with those dependencies. The [client package manifest](clientBackend/package.json) and [server package manifest](serverBackend/package.json) contain the original dependency versions and scripts.

### 1. Get the code

```bash
git clone https://github.com/khondakar22/TK_Project_SocialLifeTracker.git
cd TK_Project_SocialLifeTracker
```

### 2. Configure and start the API

Start a local MongoDB instance. The API connects to `mongodb://127.0.0.1:27017/social-life-tracker` by default. To use another database, set the `MONGODB_URI` environment variable in your shell or deployment settings. From the repository root, run:

```bash
cd serverBackend
npm install
npm start
```

The API listens on port `5000` by default. You can override it with the `PORT` environment variable.

### 3. Start the mobile client

Open a second terminal at the repository root. Check the API URLs in [the client providers](clientBackend/src/providers/) and point them to your running server. For a browser on the same computer, use `http://localhost:5000/`. On a phone, use the development computer’s reachable address.

```bash
cd clientBackend
npm install
npm run ionic:serve
```

The browser preview is useful for exploring the screens. To test native features such as camera access and SQLite storage, use a compatible Cordova device build.

## Author

Khondakar Readul Islam · [GitHub profile](https://github.com/khondakar22)
