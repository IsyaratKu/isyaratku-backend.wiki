# IsyaratKu Infrastructure and Deployment Documentation

This Wiki page provides a detailed explanation of the deployment and infrastructure setup for the IsyaratKu backend service. The backend service is hosted on Google Cloud Platform (GCP) and uses various services to ensure a robust, scalable, and secure environment for handling API requests from mobile devices.

## Infrastructure Components

### Cloud Run
The IsyaratKu backend service is deployed on Cloud Run that's fully managed compute environment that allows you to run containerized applications and automatically scales the application based on traffic and provides a secure, isolated environment. This service handles all API requests from mobile devices. 
- **Deployment**:
    - Build a Docker image of the application.
    - Push the Docker image to Google Cloud Artifact Registry.
    - Deploy the Docker image from Artifact Registry to Cloud Run.

### Firebase Authentication
Used for user authentication in the IsyaratKu backend service. that provides services to help authenticate users in the application using email/password and ensures secure access to the application.
- **Integration**:
    - Configure Firebase Authentication in the Firebase project.
    - Use Firebase Admin SDK in the backend service to verify authentication tokens.

### Firestore
Used as the primary database for storing user data, including scores and user profiles with NoSQL document database that provides live synchronization and offline support.
- **Integration**:
    - Initialize Firestore in the backend service using Firebase Admin SDK and connect it to the GCP project.
    - Perform CRUD operations to manage user data.

### Cloud Storage
Used to store user profile photos securely that unified object storage solution from live data serving to data archiving.
- **Integration**:
    - Configure Cloud Storage bucket in your GCP project.
    - Use Firebase Admin SDK connection from the Cloud Storage bucket to upload and retrieve user photos.

### Artifact Registry
Stores Docker images for the backend service where it's a single place to manage container images and language packages.
- **Deployment**:
    - Build Docker images of your backend service.
    - Push images to Artifact Registry.
    - Use these images for deployment to Cloud Run.

### Cloud Build
Automates the build and deployment process of the backend service where in this case the project is connected to the GitHub Repository that lets you build, test, and deploy applications on GCP automatically when there's a push (merge) on main branch.
- **Setup**:
    - Connect the GitHub repository to Cloud Build and create the trigger build based on the events.
    - Trigger builds automatically on code commits.

## Deployment Process
### Prerequisites

1. **GCP Project**: Ensure you have a Google Cloud Platform project set up.
2. **Firebase Project**: Ensure you have `firebase` and `firebase-admin` dependencies installed on the project and set up a Firebase project and enable Firestore, storage, and Firebase Authentication. (or if you haven't, you can look on [Firebase Setup](#firebase-setup)
3. **Docker**: Install Docker to containerize your application.
4. **gcloud CLI**: Install and configure the Google Cloud CLI.

### Firebase Setup
- Create a Firebase project on the [Firebase Console](https://console.firebase.google.com/u/0/).
- In the project overview click the **Add app** and select **Web app** 
  (In this project, the method of app integration is using web app because all of the service handling and the Firebase SDK will be done at the backend service production (server side). For the integration of using Android app, the Firebase SDK have to be added to the mobile development project)
- After registering the app, you will see a configuration snippet that includes your Firebase project's configuration (select the **npm** method for SDK setup and configuration). It will look something like this:
```js
// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
```
- Copy this configuration snippet of `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, and `appId` into your **.env** files for development and the Cloud Run environment variables for production.
- To configure the Firebase admin SDK, select **Project settings**, and navigate to the **Service accounts** tab.
- Select **Node.js** admin SDK configuration snippet and click on **Generate new private key** and download the JSON file.
- you can place the JSON file in your project directory for development only or you can copy all of the service account configuration to the **.env** files for development and the Cloud Run environment variables for production.
```
# Service Account Configuration
SERVICE_ACCOUNT_TYPE=yourtype
SERVICE_ACCOUNT_PROJECT_ID=yourprojectid
SERVICE_ACCOUNT_PRIVATE_KEY_ID=yourprivatekeyid
SERVICE_ACCOUNT_PRIVATE_KEY=yourprivatekey
SERVICE_ACCOUNT_CLIENT_EMAIL=yourclientemail
SERVICE_ACCOUNT_CLIENT_ID=yourclientid
SERVICE_ACCOUNT_AUTH_URI=yourauthuri
SERVICE_ACCOUNT_AUTH_PROVIDER_X509_CERT_URL=yourauthproviderx509certurl
SERVICE_ACCOUNT_CLIENT_X509_CERT_URL=yourclientx509certurl
SERVICE_ACCOUNT_UNIVERSE_DOMAIN=youruniversedomain
```

#### Set Up Firebase Authentication
- In the Firebase Console, navigate to **Authentication** > **Sign-in method**.
- Enable the authentication methods you want to support (e.g., Email/Password, Google Sign-In, Facebook, etc.). In this project, enable the Email/Password method.

#### Set Up Firestore Database
- Go to **Firestore Database** in the Firebase Console.
- Click on **"Create database"**.
- Choose the **Start in test mode** option for development or Select **"Start in production mode"** for production , then click **"Next"**.
- Click **"Enable"** and it will automatically connect to the Firestore on your GCP project for default.
  (if in the GCP firestore page have error like "This project is set up to use Cloud Firestore in Datastore mode. This mode can only be accessed from Google Cloud Platform", you can change the Firestore mode to native mode in the GCP console or simply type `gcloud alpha firestore databases update --type=firestore-native` in the cloud CLI).
- Navigate to **Firestore Database** (in the Firebase console) > **Rules**.
- Change the `allow read, write: if false;` to `allow read, write: if request.auth != null;` for secure rules.
- Add the firestore collection named `users`.

#### Set Up Firebase Storage
- Navigate to **Storage** in the Firebase Console.
- Click on **"Get Started"**.
- Select the default **"Start in test mode"** for development or Select **"Start in production mode"** for production.
- Click **"Enable"** and it will automatically added into the Cloud Storage on your GCP project by default.
- Change the `allow read, write: if false;` to `allow read, write: if request.auth != null;` for secure rules in the **Rules** tabs.
- add a folder named `profile_pics`.

### Deployment on Google Cloud Platform
#### Cloud Storage
- You can use the default bucket that created by Firebase

![Pasted image 20240613194407](https://github.com/IsyaratKu/isyaratku-backend/assets/87986916/cbde4d2f-1fec-4237-b15d-6c5b2c38f006)

- Save the bucket name and put it into the **.env** file of `FIREBASE_STORAGE_BUCKET`
or
- You can create the bucket manually
	- Location type : Region - **asia-southeast2 (Jakarta)**
	- Set **Standard** class for the default class
	- Enforce public access prevention
	- Fine-grained access control
- After the bucket is created, you can connect it to the Firebase storage through the **Add bucket** section
- Save the bucket name and put it into the **.env** file of `FIREBASE_STORAGE_BUCKET`

#### Firestore
![Pasted image 20240613195320](https://github.com/IsyaratKu/isyaratku-backend/assets/87986916/cfb45cfd-03b6-4d93-ae34-433a666ed953)

- Use the **(default)** database ID and change it from Datastore mode into Native mode by click "Unlink Database" and switch to native mode
- Create a collection named `users`, add a default document to the collection of the user id and the fields of the document.
- Because it's the default database, so it'll automatically connect to the Firebase.

#### Secret Manager
- Create secrets from the **.env** file
![Pasted image 20240613194319](https://github.com/IsyaratKu/isyaratku-backend/assets/87986916/e847cd7a-0ec4-4a60-b734-d6eb306ebeb2)

#### Cloud Run
Because this project use automation continuous deployment from GitHub repository, so this Wiki page will provide the Cloud Run service using "Continuously deploy from a repository"

- Create service with "Continuously deploy from a repository" and set up the Cloud Build
- In the Cloud Build setup, use GitHub as the repository provider and choose the repository.
- In the build configuration choose the main branch and Dockerfile as the build type.
  (this will automatically create cloud build trigger and the container image in the artifact registry).
- set **asia-southeast2 (Jakarta)** as the region.
- set **Allow unauthenticated invocations** as the authentication for setting it as a public REST API
- In the container section, add all of the environment that required.
- Set the service account to **Default compute service account** or create a new service account that have - `Cloud Run Admin` role

or if you want to create the service using artifact registry manually

- Create artifact registry repository
	- Format : Docker
	- Mode : Standard
	- Location type : Region - **asia-southeast2 (Jakarta)**
- Authenticate Docker to your Artifact Registry
  ```bash
  gcloud auth configure-docker asia-southeast2-docker.pkg.dev
  ```
- Build and push docker image
  ```bash
  docker build -t asia-southeast2-docker.pkg.dev/your-project-id/your-repo-name/your-container-name:v1 .
  ```
  ```bash
  docker push asia-southeast2-docker.pkg.dev/your-project-id/your-repo-name/your-container-name:v1
  ```
- Create Cloud Run Service and choose "Deploy one revision from an existing container image"
	- Container image URL : `asia-southeast2-docker.pkg.dev/your-project-id/your-repo-name/your-container-name:v1`
	- Region : **asia-southeast2 (Jakarta)**
	- set **Allow unauthenticated invocations** as the authentication for setting it as a public REST API
	- In the container section, add all of the environment that required.
	- Set the service account to **Default compute service account** or create a new service account that have - `Cloud Run Admin` role

---

By following this guide, you can set up, deploy, and manage the IsyaratKu backend service on Google Cloud Platform efficiently.

---

Feel free to adjust and expand the content based on your specific needs and configurations. This guide provides a comprehensive overview and step-by-step instructions for deploying your backend service.