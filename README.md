<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cover Page Generator - SUST</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f4f4f4;
    }
    .container {
      max-width: 900px;
      margin: auto;
      padding: 20px;
      background: white;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    h1, h2 {
      text-align: center;
    }
    form {
      display: flex;
      flex-wrap: wrap;
      gap: 15px;
    }
    label {
      flex: 1 1 45%;
    }
    input, select {
      width: 100%;
      padding: 8px;
      margin-top: 5px;
    }
    #preview {
      margin-top: 30px;
      padding: 30px;
      border: 1px solid #ccc;
    }
    .logo {
      text-align: center;
      margin-bottom: 20px;
    }
    .logo img {
      width: 100px;
    }
    .btn {
      margin-top: 20px;
      padding: 10px 20px;
      background-color: #007bff;
      color: white;
      border: none;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Cover Page Generator</h1>
    <form id="coverForm">
      <label>Course No.: <input type="text" id="courseNo" /></label>
      <label>Course Title: <input type="text" id="courseTitle" /></label>
      <label>Experiment No.: <input type="text" id="experimentNo" /></label>
      <label>Title of Experiment: <input type="text" id="experimentTitle" /></label>
      <label>Submitted By: <input type="text" id="submittedBy" /></label>
      <label>Roll: <input type="text" id="roll" /></label>
      <label>Batch: <input type="text" id="batch" /></label>
      <label>Section: <input type="text" id="section" /></label>
      <label>Date of Experiment: <input type="date" id="date" /></label>
    </form><button class="btn" onclick="generateCover()">Generate</button>

<div id="preview">
  <div class="logo">
    <img src="data:image/png;base64,REPLACE_THIS_WITH_BASE64" alt="SUST Logo" />
  </div>
  <h2>Shahjalal University of Science and Technology</h2>
  <p><strong>Course No.:</strong> <span id="pCourseNo"></span></p>
  <p><strong>Course Title:</strong> <span id="pCourseTitle"></span></p>
  <p><strong>Experiment No.:</strong> <span id="pExperimentNo"></span></p>
  <p><strong>Title of Experiment:</strong> <span id="pExperimentTitle"></span></p>
  <p><strong>Submitted By

