import json

def lambda_handler(event, context):

    print("Event Received:", event)

    # S3 Trigger
    if 'Records' in event:
        for record in event['Records']:
            bucket = record['s3']['bucket']['name']
            file_name = record['s3']['object']['key']

            print("S3 Upload Detected")
            print("Bucket Name:", bucket)
            print("File Name:", file_name)

        return {
            'statusCode': 200,
            'body': json.dumps('S3 Trigger Executed Successfully!')
        }

    # HTTP API Trigger
    else:
        print("HTTP API Trigger Executed")

        return {
            'statusCode': 200,
            'body': json.dumps('Hello from Lambda HTTP Trigger!')
        }
..............
<!DOCTYPE html>
<html>
<head>
  <title>Firebase Form</title>
</head>

<body>

<h2>Student Form</h2>

<input type="text" id="name" placeholder="Enter Name"><br><br>

<input type="text" id="branch" placeholder="Enter Branch"><br><br>

<input type="number" id="age" placeholder="Enter Age"><br><br>

<button onclick="saveData()">Submit</button>

<script type="module" src="script.js"></script>

</body>
</html>
//////////////////////////////////////////////////////////////////////////////////////////////////////////
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";

import {
  getFirestore,
  collection,
  addDoc
} from "https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js";

// 🔥 Your Firebase Config

const firebaseConfig = {
  apiKey: "AIzaSyCmrR9-X4lW9VFOFLZO0ze8u6kMJiOy3gg",
  authDomain: "sayali-b8e32.firebaseapp.com",
  projectId: "sayali-b8e32",
  storageBucket: "sayali-b8e32.firebasestorage.app",
  messagingSenderId: "539820167127",
  appId: "1:539820167127:web:5ff73eccf09cbc840c4592",
  measurementId: "G-MXKW83MS32"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);

const db = getFirestore(app);

// Save Data Function
window.saveData = async function () {

  let name = document.getElementById("name").value;

  let branch = document.getElementById("branch").value;

  let age = document.getElementById("age").value;

  try {

    await addDoc(collection(db, "students"), {

      Name: name,
      Branch: branch,
      Age: age

    });

    alert("Data Stored Successfully");

  }

  catch(error) {

    alert(error);

  }

}
............
RULES OF ASS8
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    // allow everything (for testing)
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
