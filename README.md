# GYM · Exercise Finder

GYM is a React app for finding exercises and exploring how to perform them. [Open the live app](https://gym-mwebsite.vercel.app/)

## Features

- Search by exercise name, body part, target muscle, or equipment.
- Open an exercise to see an animated demonstration and its muscle and equipment details.
- Find related exercises that use the same muscle or equipment, along with YouTube videos for the selected exercise.

## Run locally

Install Node.js and npm, then run these commands.

```sh
git clone https://github.com/anshgupta-007/GYM.git
cd GYM
npm ci
npm start
```

Open [http://localhost:3000](http://localhost:3000). Run `npm run build` to generate the production files in `build/`.

## Tech stack and data sources

The frontend uses React, Material UI, and React Router. ExerciseDB supplies exercise data and GIFs. YouTube Search and Download supplies related videos. Both APIs are accessed through RapidAPI and require active access and available quota.
