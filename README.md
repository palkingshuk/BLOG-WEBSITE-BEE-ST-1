# MyBlog

A small full-stack blog. Users can register, log in, and write posts with a cover image and rich text. The header in the app calls it "MyBlog".

The repo also holds an unrelated notebook, `EDA_on_havells_data.ipynb` (see the end of this page).

## Features

- Register, log in and log out. Passwords are hashed with bcrypt and the session is a JWT stored in a cookie.
- Home page with the 20 newest posts.
- Create a post with a title, summary, cover image and formatted content (Quill editor).
- Read a single post.
- Edit a post. The API only allows the author to do this.

There is no delete feature.

## Tech used

- **Client:** React 18 (Create React App), React Router, React Quill, date-fns
- **API:** Node.js, Express, MongoDB with Mongoose, JWT, bcryptjs, Multer for uploads

## Run it locally

You need Node.js, Yarn and a MongoDB database.

```bash
git clone https://github.com/palkingshuk/BLOG-WEBSITE-BEE-ST-1.git
cd BLOG-WEBSITE-BEE-ST-1
```

**1. Set your own database and secret.** In `api/index.js`, put your MongoDB connection string in `mongoose.connect(...)` and your own random value in the `secret` constant. Do not commit them.

**2. Start the API** on port 4000. The `api` folder has no `package.json`, so install the packages by name:

```bash
cd api
npm install express cors mongoose@6 bcryptjs jsonwebtoken cookie-parser multer
node index.js
```

Use Mongoose 6. The edit route calls `postDoc.update()`, which was removed in Mongoose 7.

**3. Start the client** on port 3000, in a second terminal from the repo root. `react-router-dom` is used in the code but missing from `client/package.json`, so add it:

```bash
cd client
yarn add react-router-dom@6
yarn start
```

Open http://localhost:3000. The API only accepts browser requests from that address.

## API routes

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/register` | Create a user |
| POST | `/login` | Log in and set the `token` cookie |
| GET | `/profile` | Return the logged-in user |
| POST | `/logout` | Clear the cookie |
| GET | `/post` | List the 20 newest posts |
| GET | `/post/:id` | Get one post |
| POST | `/post` | Create a post (form data, cover in `file`) |
| PUT | `/post` | Update a post (author only) |
| GET | `/test` | Check that the server is up |

Uploaded covers are saved in `api/uploads` and served from `/uploads`.

## Known limitations

- Error handling is thin. For example, creating a post without being logged in throws an error that can stop the API.
- Post HTML is shown without being sanitised.
- The API address `http://localhost:4000` is hard-coded in the client.

## The Havells notebook

`EDA_on_havells_data.ipynb` is a separate Google Colab notebook. It explores and cleans a customer table of 1,000 rows with pandas: it drops columns with many missing values, removes some outlier rows and plots a few columns. The work ends at a cleaned table of 990 rows and 37 columns, with no model. The data file, `Havells_Data_Snapshots.xlsx`, is not in the repo, so the notebook cannot be re-run as it is.
