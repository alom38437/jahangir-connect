# jahangir-connect
Friends, Dating, Chat and Premium Social Platform
// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional
const firebaseConfig = {
  apiKey: "AIzaSyA2_ekrrnnau37xo600-CwRgvIPy6Hcn3Y",
  authDomain: "jahangir-connect-5df3b.firebaseapp.com",
  projectId: "jahangir-connect-5df3b",
  storageBucket: "jahangir-connect-5df3b.firebasestorage.app",
  messagingSenderId: "778386977007",
  appId: "1:778386977007:web:65255a60f6308326e3eb1a",
  measurementId: "G-12NJBJN0G3"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
