# etomax<!DOCTYPE html>
<html>
<head>
    <title>Etomax Code Runner</title>
    <style>
        body { margin:0; font-family:Arial; background:#111; color:white; }
        .container { display:flex; height:100vh; }
        .editor { width:50%; padding:10px; display:flex; flex-direction:column; gap:10px; }
        textarea { height:30%; background:#1e1e1e; color:#00ffcc; border:none; padding:10px; }
        button { padding:10px; background:#00ffcc; border:none; cursor:pointer; font-weight:bold; }
        iframe { width:50%; background:white; border:none; }
    </style>
</head>
<body>

<div class="container">
    <div class="editor">
        <textarea id="htmlCode" placeholder="HTML"></textarea>
        <textarea id="cssCode" placeholder="CSS"></textarea>
        <textarea id="jsCode" placeholder="JavaScript"></textarea>
        <button onclick="runCode()">Run</button>
        <button onclick="saveCode()">Save & Generate Link</button>
    </div>
    <iframe id="output"></iframe>
</div>

<script type="module">

import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
import { getFirestore, addDoc, collection, getDoc, doc } 
from "https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js";

const firebaseConfig = {
  apiKey: "AIzaSyBvGC954uErtEgxHeB8n9y474-jptVZnLs",
  authDomain: "etomax-88fa2.firebaseapp.com",
  projectId: "etomax-88fa2",
  storageBucket: "etomax-88fa2.firebasestorage.app",
  messagingSenderId: "899177481180",
  appId: "1:899177481180:web:01f4eed3dd32036ce2c519",
  measurementId: "G-B6XBVLHM3M"
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

window.runCode = function() {
    let html = htmlCode.value;
    let css = "<style>" + cssCode.value + "</style>";
    let js = "<script>" + jsCode.value + "<\/script>";
    output.srcdoc = html + css + js;
}

window.saveCode = async function() {
    let docRef = await addDoc(collection(db, "projects"), {
        html: htmlCode.value,
        css: cssCode.value,
        js: jsCode.value
    });

    alert("Project saved! Link: " + window.location.origin + "?id=" + docRef.id);
}

const urlParams = new URLSearchParams(window.location.search);
const id = urlParams.get("id");

if(id){
    const docRef = doc(db, "projects", id);
    const docSnap = await getDoc(docRef);
    if(docSnap.exists()){
        const data = docSnap.data();
        htmlCode.value = data.html;
        cssCode.value = data.css;
        jsCode.value = data.js;
        runCode();
    }
}

</script>

</body>
</html>
