# Step-by-Step Guide to Setup RCO Project

## Prepare offline installation

1. **Download the RCO Project:**

   Download the latest version of the RCO project from the repository's homepage onto your internet-connected device.

2. **Prepare the Project:**

   - Open the downloaded folder and navigate to the root directory of the RCO project.

   - Run `yarn install` to install the project dependencies.

   - Run `yarn build` to build the project. This will generate the necessary files in the **dist** folder.

3. **Zip the Project:**

   - Zip up the **dist** folder along with **server.mjs** containing the built project. This zipped file will be used for deployment.

## Perform offline installation

4. **Transfer to Target Device:**

   Transfer the zipped **dist** folder to the target device where you want to deploy the RCO project.

5. **Install Node.js:**

   Node.js required for the RCO project on the target device. Visit the official [Node.js website](https://nodejs.org) to download and install the `v18` version.

6. **Extract the Project:**

   - On the target device, open the folder where you transferred the zipped folder.

   - Extract the contents of the zipped file to obtain the **dist** folder and **server.mjs** file.

7. **Run the Server:**

   - Open the command prompt or terminal on the target device.

   - Navigate to the extracted folder path.

   - Run the server by executing the command: `node server.mjs`. This will initiate the server, and it will start running on port `8080`.

8. **Access the RCO Project:**

   - Launch a web browser on the target device.

   - Enter `localhost:8080` in the browser's address bar and press Enter. This will access the running RCO project.

By following these steps, you will successfully set up the RCO project on your target device and be able to work with the application efficiently.
