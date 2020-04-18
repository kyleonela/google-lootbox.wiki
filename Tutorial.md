# Google Lootbox

## Overview
Google Lootbox is a loot box simulation mobile application using the Google Play Billing Library with in-app purchases written in Java and Firebase. The purpose of the application was to showcase most of the concepts learned through out the semester using Android Studio. The user is able to register and login to an account using Firebase authentication and the user data is stored in Firebase Firestore. Once logged in, the user is able to see their information in the Home page as well as additional details in their profile. The store page implements the Google Play Billing Library, once the purchase item is pressed an item is randomly generated and that information is also stored in Firestore. The item the user receives is view able in the "My Inventory" page which displays the items in a RecyclerView.

## Getting Started
To begin, the user needs to install Android Studio. First, create a blank project. Next, Firebase needs to be implemented. For this project, it was rather simple to connect Firebase with the Firebase Assistant. Use the Firebase Assistant by going to Tools --> Firebase then follow the steps in the Firebase Authentication and Firebase Firestore sections. The project dependencies are shown in the images below.

**Project Dependencies**

![image](https://user-images.githubusercontent.com/44624552/79520736-739c7480-8025-11ea-92cd-ed4fc90b0856.png)

**App Dependencies**

![image](https://user-images.githubusercontent.com/44624552/79520514-07217580-8025-11ea-85cb-d6094f870695.png)


## Step-by-Step Code

### RegisterActivity
Initially, two activities were created in addition to MainActivity: LoginActivity and RegisterActivity. In RegisterActivity, there are 5 EditTexts with include firstName, lastName, email, password, and confirmPassword as well as a Button, signUpButton. Once signUpButton is pressed, the values of the EditTexts are extracted and checked for any incorrect or missing values. Once the checks are passed, a ProgressBar loads at the bottom of the screen indicating Firebase create new user has begun. The user id is needed to progress so we must setup FirebaseAuth and FirebaseFirestore as such (in onCreate):

![image](https://user-images.githubusercontent.com/44624552/79521666-b6f7e280-8027-11ea-90bf-c2bba4d06515.png)

Next, we call createUserWithEmailAndPassword() passing in the email and password and add an addOnCompleteListener(). Once the create is successful, we create a DocumentReference object that points to the Firebase table in the "users" table. A HashMap is created and the firstName, lastName, and email is stored. Lastly, this data is sent to Firestore. If successful, the account is created and we move to the MainActivity. The full code snippet using Firebase is shown below:

![image](https://user-images.githubusercontent.com/44624552/79521538-697b7580-8027-11ea-8abc-c153e38e80ab.png)

**Register Activity XML**

![image](https://user-images.githubusercontent.com/44624552/79521112-5c11bb80-8026-11ea-9aa6-25a26fbfc969.png)

As for the database structure for the signing up for an account, we made it simple with a firstName, lastName, and email all in the Users table.

![image](https://user-images.githubusercontent.com/44624552/79603222-e8b98980-80b9-11ea-90fb-45b388126c8f.png)


### LoginActivity
Once an account is created, the user is able to login using their email and password. Once successful, the user is logged in and we move to the MainActivity. If there is no account, you can select sign up at the bottom of the screen. This screen was mainly UI. The only logic in this activity is extracting the email and password and using Firebase Authentication's signInWithEmailAndPassword() method.

**Login Activity XML**

![image](https://user-images.githubusercontent.com/44624552/79521073-47cdbe80-8026-11ea-9952-6317807f8270.png)


### MainActivity
The MainActivity is almost all UI. There are three buttons on the screen, each going to their respective activities: StoreActivity, ProfileActivity, and InventoryActivity. The only logic on this page is using Firebase to fetch the data in Firestore and display the first name of the user in the title as well as a log out button. Fetching the first name from Firestore and displaying it in the title is shown below (in onCreate). In this case, welcomeText is the title text which initially displays "Welcome":

![image](https://user-images.githubusercontent.com/44624552/79522702-61710500-802a-11ea-8493-4eb54ed9517a.png)

**MainActivity XML**

![image](https://user-images.githubusercontent.com/44624552/79522987-202d2500-802b-11ea-9e3d-76fa05b87fd3.png)


### ProfileActivity
For the ProfileActivity, a simple UI was implemented. The whole purpose of this page was to display the user information from Firebase.

**ProfileActivity XML**

![image](https://user-images.githubusercontent.com/44624552/79523118-6e422880-802b-11ea-8207-2024bcddc2d2.png)

### StoreActivity
This is where the Google Play Billing Library There is a significant amount of logic code implemented in StoreActivity. However, most of this is  From the UI side, there is just a single button for the user to press that gives them a random item. Once the button is pressed, a random item is generated and stored in Firebase. In the logic, the user must create an instance of BillingClient calling newBuilder(). Next establish a connection to Google Play with BillingClientStateListener.

![image](https://user-images.githubusercontent.com/44624552/79625503-926b3b80-80f7-11ea-88a0-50b403d6857d.png)

Next we must query for in-app purchases using querySkuDetailsAsync(), launch the billing flow, and enable the purchase of an in-app product:

![image](https://user-images.githubusercontent.com/44624552/79625583-ed049780-80f7-11ea-9230-e1f5d0828ff5.png)

Lastly, store the data in Firebase:

![image](https://user-images.githubusercontent.com/44624552/79625639-453b9980-80f8-11ea-9212-95bf0b6ce719.png)

**StoreActivity XML**

![image](https://user-images.githubusercontent.com/44624552/79625041-2935f900-80f4-11ea-94af-0efcb0759a98.png)

To learn more, most of the code implemented in this activity was from the official Google Play Billing Library Documentation at https://developer.android.com/google/play/billing/billing_library_overview.

### InventoryActivity
In this activity, all of the items received from the store that was stored in Firestore will be displayed in a RecyclerView. The items were fetched from the items table and itemsList collection displayed below:

**Items Table**

![image](https://user-images.githubusercontent.com/44624552/79625355-bbd79780-80f6-11ea-8192-05c5d3d91a2b.png)

**InventoryActivity XML**

![image](https://user-images.githubusercontent.com/44624552/79625184-330c2c00-80f5-11ea-9467-b32fe9b5cfee.png)


## Further Discussion/Conclusions
To conclude, Google Lootbox is a loot box style simulation application using the Google Play Billing Library with in-app purchases. The purpose is to showcase the concepts learned throughout the semester with Android Studio. It was interesting working with the Google Play Billing Library and their in-app purchase system. One problem we had was that we needed to delete the emulator's cache if purchases were not working. This was the only problem we encountered and we still are not sure how to solve this without deleting the cache. 

The GitHub repository is located at https://github.com/onelak/google-lootbox


