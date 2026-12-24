# Movie Explorer React Application

## Features
- Search movies by title
- Browse popular movies
- Filter by movie genre
- View details, overview, release date, runtime and ratings
- Responsive design
- Loading indicator, empty state and API error handling
- React components, Hooks, state and React Router

## Run in VS Code
1. Install Node.js.
2. Extract this ZIP and open the `Movie_Explorer_React` folder in VS Code.
3. Open Terminal > New Terminal.
4. Run `npm install`.
5. Create a file named `.env` in the project root.
6. Add: `VITE_TMDB_API_KEY=YOUR_TMDB_API_KEY`
7. Get a free API key from https://www.themoviedb.org/ (Account Settings > API).
8. Run `npm run dev` and open the localhost link shown in terminal.

After changing `.env`, restart the dev server (Ctrl+C, then `npm run dev`).

## GitHub / Deployment
Upload the project source files to a GitHub repository. Do not upload `node_modules` or your real `.env` API key. Run `npm run build` to create `dist`.
For deployment, set `VITE_TMDB_API_KEY` as an environment variable in your hosting service and configure the build command as `npm run build` and output folder as `dist`. GitHub Pages does not automatically read your local `.env` file.

Movie data is provided by TMDB. This project is not endorsed or certified by TMDB.
