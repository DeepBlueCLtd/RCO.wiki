# Step-by-Step Guide to Setup RCO Soul Backend

## Prepare offline installation

1. **Download the RCO-Soul Project:**

   Download the latest version of the RCO-Soul project from the repository's homepage onto your internet-connected device.

2. **Prepare the Project:**

   - Open the downloaded folder and navigate to the root directory.

   - Run `npm install` to install the project dependencies.

   - Create `.env` file at the root of the project and paste the following lines in it

      - PORT=8000
      - VITE_API_URL=http://localhost:8000/api/tables
      - EXTENSIONS=/absolute-path-to-extension-directoy
 

3. **Zip the Project:**

   - Zip up the entire folder. This zipped folder will be used for deployment.

## Perform offline installation

4. **Transfer to Target Device:**

   Transfer the zipped folder to the target device where you want to deploy.

5. **Install Node.js:**

   Node.js is required for the RCO-Soul project on the target device. Visit the official [Node.js website](https://nodejs.org) to download and install the `v18` version.

6. **Extract the Project:**

   - On the target device, open the folder where you transferred the zipped folder.

   - Extract the contents of the zipped folder to obtain project.

7. **Run the Server:**

   - Open the command prompt or terminal on the target device.

   - Navigate to the extracted folder path.

   - Run the server by executing the command: `npm run dev:soul`. This will initiate the server, and it will start running on port `8000`.

8. **Verify server running:**

   - Launch a web browser on the target device.

   - Enter `http://localhost:8000/api/tables` in the browser's address bar and press Enter. This should give you the following tables list:

```
{
  "data": [
    {
      "name": "configData"
    },
    {
      "name": "sqlite_sequence"
    },
    {
      "name": "address"
    },
    {
      "name": "catCave"
    },
    {
      "name": "catCode"
    },
    {
      "name": "catHandle"
    },
    {
      "name": "department"
    },
    {
      "name": "itemCave"
    },
    {
      "name": "itemCode"
    },
    {
      "name": "itemHandle"
    },
    {
      "name": "mediaType"
    },
    {
      "name": "organisation"
    },
    {
      "name": "platform"
    },
    {
      "name": "project"
    },
    {
      "name": "protectiveMarking"
    },
    {
      "name": "vaultLocation"
    },
    {
      "name": "vault"
    },
    {
      "name": "destruction"
    },
    {
      "name": "dispatch"
    },
    {
      "name": "batch"
    },
    {
      "name": "user"
    },
    {
      "name": "audit"
    },
    {
      "name": "item"
    }
  ]
}
```


By following these steps, you will successfully set up the backend server required for RCO frontend on your target device and be able to work with the application efficiently.
