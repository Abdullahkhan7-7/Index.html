# Index.html<!DOCTYPE html>
<html>
<head>
  <title>My Portfolio</title>
  <style>
    body {
      background: #000;
      color: white;
      font-family: Arial;
      text-align: center;
    }

    .profile img {
      width: 100px;
      border-radius: 50%;
    }

    .stats {
      display: flex;
      justify-content: center;
      gap: 20px;
      margin: 10px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 5px;
    }

    .grid img {
      width: 100%;
      height: 100px;
      object-fit: cover;
    }

    a {
      color: lightblue;
    }
  </style>
</head>

<body>

<div class="profile">
  <img src="https://via.placeholder.com/100">
  <h2>Abdullah</h2>
  <p>Junior Developer 💻</p>
</div>

<div class="stats">
  <div><b>2</b><br>Posts</div>
  <div><b>19</b><br>Followers</div>
  <div><b>12</b><br>Following</div>
</div>

<a href="#">yourportfolio.vercel.app</a>

<div class="grid">
  <img src="https://via.placeholder.com/150">
  <img src="https://via.placeholder.com/150">
  <img src="https://via.placeholder.com/150">
</div>

</body>
</html>
