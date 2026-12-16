# Assignment 9 — Blog Application using CRUD

A complete React blog application that uses Axios to communicate with JSON Server. It supports creating, viewing, editing, deleting, and searching blog posts. Each post can contain up to 1,000 words, multiple image URLs, and multiple video URLs.

## 1. Technologies used

- React 19 — user interface
- Vite 8 — development server and production build
- Axios — HTTP requests to the REST API
- JSON Server 0.17.4 — mock REST API backed by `db.json`
- Plain CSS — responsive page styling

## 2. Requirements

Install Node.js **20.19 or newer in the 20.x line, or 22.12 or newer**. Vite 8 requires one of those supported Node.js versions.

Check that Node.js and npm are installed:

```bash
node -v
npm -v
```

If the `node` command is not found, install the current Node.js LTS release from https://nodejs.org/ and reopen Terminal or VS Code.

## 3. Open the project

1. Download and unzip the project folder.
2. Open VS Code.
3. Select **File → Open Folder**.
4. Select the `assignment-9-blog-app` folder (the folder containing `package.json`).
5. Open the VS Code terminal using **Terminal → New Terminal**.

Do not open only the `src` folder. The terminal must be inside the folder containing `package.json`.

## 4. Install dependencies

Run this once from the project folder:

```bash
npm install
```

This installs React, React DOM, Vite, the React Vite plugin, Axios, and JSON Server. It creates `node_modules/` and `package-lock.json` on your computer.

## 5. Start JSON Server (Terminal 1)

Open the first terminal and run:

```bash
npm run server
```

You should see JSON Server start on port `3001`. Keep this terminal open while using the application.

Check the API in your browser:

```text
http://localhost:3001/blogs
```

You should see the blog records from `db.json` as JSON data.

## 6. Start React (Terminal 2)

Open a **second** terminal in the same project folder. Do not stop the first terminal. Run:

```bash
npm run dev
```

Vite will show a local address, normally:

```text
http://localhost:5173
```

Open that address in Chrome. The blog application should appear.

**Important:** Both terminals must remain running: one for JSON Server and one for Vite.

## 7. How to use the application

### Add a blog

1. Click **New blog**.
2. Enter a title and author name.
3. Write the blog content. The counter shows the number of words.
4. Keep the content at or below 1,000 words.
5. Optionally paste image URLs and/or video URLs. Add one URL per line.
6. Click **Publish blog**.

### View a blog

Click a blog's title, image, or **Read story** area. The full post opens in a reader window, including its images and videos.

### Edit a blog

Click **Edit** on a blog card, change the fields, and click **Save changes**.

### Delete a blog

Click **Delete** and confirm the browser's confirmation message. The post is removed from the list and from `db.json`.

### Search for a blog

Type a word in the search box. The application searches the title, author name, and blog content. Clear the search to show all posts again.

## 8. Adding images and videos

This version uses **public media URLs**, rather than file uploads. This keeps the application simple and works with JSON Server.

- For an image, paste a publicly accessible image URL, such as a direct `.jpg`, `.png`, or `.webp` link.
- For a video, paste a YouTube link or a direct video URL such as an `.mp4` or `.webm` link.
- Put each URL on its own line.
- The app checks that each link is a valid HTTP or HTTPS URL before saving.

YouTube links are embedded in the blog reader. Direct video links are displayed in a video player. A media URL must be publicly accessible for it to load in the browser.

## 9. Important project files

```text
assignment-9-blog-app/
├── db.json
├── index.html
├── package.json
├── vite.config.js
├── README.md
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── index.css
    ├── api/
    │   └── blogApi.js
    ├── components/
    │   ├── BlogCard.jsx
    │   ├── BlogDetails.jsx
    │   ├── BlogForm.jsx
    │   └── BlogMedia.jsx
    └── utils/
        └── blogUtils.js
```

### What each important file does

- `src/App.jsx`: main application, fetches blogs and manages create, update, delete, search, and page states.
- `src/api/blogApi.js`: all Axios API functions.
- `src/components/BlogForm.jsx`: create/edit form and 1,000-word validation.
- `src/components/BlogCard.jsx`: blog preview cards and card actions.
- `src/components/BlogDetails.jsx`: full blog reader.
- `src/components/BlogMedia.jsx`: displays images, YouTube embeds, and direct video links.
- `src/utils/blogUtils.js`: word counting, URL parsing, date formatting, and API error messages.
- `db.json`: JSON Server database. JSON Server updates this file when you add, edit, or delete blogs.

## 10. API endpoints used

| Operation | HTTP method | Endpoint |
|---|---|---|
| Get all blogs | GET | `http://localhost:3001/blogs` |
| Get one blog | GET | `http://localhost:3001/blogs/:id` |
| Add a blog | POST | `http://localhost:3001/blogs` |
| Update a blog | PUT | `http://localhost:3001/blogs/:id` |
| Delete a blog | DELETE | `http://localhost:3001/blogs/:id` |

The application uses the GET, POST, PUT, and DELETE operations through Axios.

## 11. How to test the assignment requirements

1. **Create:** publish a new blog and confirm that it appears in the list.
2. **Read:** open the new blog and confirm that the full content is displayed.
3. **Update:** edit the title or content and save. Confirm the card shows the changed information.
4. **Delete:** delete the test blog and confirm it disappears.
5. **Search:** search for a word that appears in a title or blog body, then try a word that does not exist.
6. **1,000-word maximum:** paste more than 1,000 words into the content box. The counter turns into an over-limit warning and publishing is disabled until the content is within the limit.
7. **Images/videos:** add a public image URL and a YouTube or direct video URL, publish, and open the blog reader.
8. **Loading indicator:** refresh the page while JSON Server is running. The loading message appears while the API request is in progress.
9. **API error:** stop JSON Server with `Control + C` in Terminal 1, then refresh the web page. An API connection error and a retry button should appear. Start JSON Server again to restore the application.
10. **No blogs available:** stop JSON Server, change the database to `{ "blogs": [] }`, save `db.json`, and restart JSON Server. The application will show its empty-state message. You can also delete all sample blogs from the UI.

## 12. Common problems

### `npm: command not found` or `node: command not found`

Install Node.js, close and reopen Terminal, then run `node -v` and `npm -v` again.

### Vite says the Node.js version is not supported

Update Node.js to 20.19+ (20.x) or 22.12+ (or a newer supported release), then run `npm install` again.

### The page says it cannot connect to JSON Server

Make sure Terminal 1 is still running `npm run server`. Confirm that `http://localhost:3001/blogs` opens in your browser.

### Port 3001 is already in use

Close the other process using port 3001, or stop the other JSON Server instance before running `npm run server` again.

### Port 5173 is already in use

Vite may offer another port, such as 5174. Open the exact local URL shown in Terminal 2.

### The page is blank after changing files

Check the browser console and the Vite terminal for the first error. Confirm that the file names and import paths match the structure shown above.

## 13. Stop the project

In each terminal, press **Control + C** to stop the running process.

## 14. Build check

To verify that the React application can be bundled, run:

```bash
npm run build
```

Vite writes the production build to the `dist/` folder. This is a build check; JSON Server still needs to run separately for the app's blog data.
