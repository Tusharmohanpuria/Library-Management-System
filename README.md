# Library Management System

A web system for a college library, made for IIIT Manipur. Every book copy has a QR code, and members can borrow a book by scanning it. I built it with MongoDB, Express, React and Node.js.

[![Library Management System, a tour of the features](./Thumbnail/Features.gif)](https://www.youtube.com/watch?v=-lDDzrqdD-8)

## What you can do

As a librarian:

- Add a book by its ISBN and have the details filled in, or add books from a CSV file.
- Print a QR code for each copy.
- Add members one at a time, which emails an ID card with a QR code, or in bulk from a CSV or Excel file.
- Issue and return books by scanning codes.
- Show a UPI payment QR code for a late fine of 10 rupees a day, then confirm the payment by hand.

As a member:

- Browse books, check them out yourself by scanning the copy, and read or write reviews.

The server also emails a reminder when a due date is close, and a one time code to reset a password.

## How it works

- `frontend/` is a React app. It reads the camera to scan QR codes and calls the API.
- `backend/` is an Express API with MongoDB through Mongoose.
- Book details come from the Google Books API, with web pages as a fallback for missing fields.
- Gmail sends the emails through Nodemailer.

## Run it

You need Node.js, MongoDB and OpenSSL. First, for either way:

1. Copy `backend/.env.example` to `backend/.env` and fill in `PORT`, `MONGO_URL` and `MAIL_PASSWORD` (a Google app password).
2. Set your own sender email in `auth.js`, `notification.js` and `recovery.js` under `backend/src/routes/`, and your UPI ID in `Return.js`.

On Windows, run `run.bat` as Administrator. It installs the packages, creates a self-signed certificate, builds the app and starts it over HTTPS.

To start it by hand over HTTP instead, put `REACT_APP_API_URL` in `frontend/.env`. It is the address of the backend and must end with a slash.

```bash
cd backend
npm install
node "admin(First_User).js"
npm run start-http
```

```bash
cd frontend
npx yarn
npm start
```

The second backend command creates the first admin account. Its login is set in that file, so change the password before real use. The command writes to the default local database, so edit the file if you change `MONGO_URL`. `run.sh` is meant for Linux, but it uses folder names with capital letters and will not find the folders as they are.

## Videos

- [Features](https://www.youtube.com/watch?v=-lDDzrqdD-8), [deployment](https://www.youtube.com/watch?v=ElKrKhBErGQ) and [final demo](https://www.youtube.com/watch?v=YOPJ7nz6FaA) on YouTube
- The same three are in [`Videos/`](Videos)

## What I would do next

The API does not yet check who is calling it, and it trusts an admin flag sent by the browser. Proper login tokens and server side permission checks come first.

## License

MIT, see [LICENSE](LICENSE).
