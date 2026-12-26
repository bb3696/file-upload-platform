# File upload client

The React client has two routes. [Upload](src/components/FileUploadForm.jsx) sends a multipart form to the API. [Lookup](src/components/FileLookupPage.jsx) sorts files by upload time and asks for confirmation before deleting a file.

## Local development

Start the [Spring Boot API](../backend/README.md) with isolated test resources. From the `frontend` directory, use Node.js 22.12+ and npm. Create a local `.env.local` file to override the repository endpoints before starting Vite.

```dotenv
VITE_UPLOAD_URL=http://127.0.0.1:8080/api/files/upload
VITE_LOOKUP_URL=http://127.0.0.1:8080/api/files
VITE_DELETE_URL=http://127.0.0.1:8080/api/files/delete
```

```sh
npm ci
npm run dev
```

Open the URL printed by Vite and choose **Upload File** or **View Files**. The client appends the filename to `VITE_DELETE_URL`. The lookup response should be an array of records with `filename`, `uploadTime`, `s3Url` and numeric `size` in bytes.

Run `npm run build` to generate the static bundle in `dist/`. All `VITE_*` values are visible to the browser, so keep credentials out of these settings.

[Project overview](../README.md)
