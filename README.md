# MUSIC-IS-MY-WORLD
ALL TYPE  OF AUDIO MUSIC AVAILABLE HERE
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', sans-serif;
  background-color: #121212;
  color: #fff;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
  background: rgba(0, 0, 0, 0.6);
  position: fixed;
  width: 100%;
  top: 0;
  z-index: 100;
}

.logo {
  font-weight: 800;
  font-size: 1.5rem;
}

nav a {
  color: #ddd;
  margin: 0 10px;
  text-decoration: none;
  font-weight: 500;
}

nav a:hover {
  color: #fff;
}

.auth a {
  margin-left: 15px;
  text-decoration: none;
  font-weight: 600;
}

.auth .join {
  padding: 8px 15px;
  background-color: #222;
  border-radius: 20px;
}

.auth .upload {
  padding: 8px 15px;
  background-color: #00c16a;
  color: white;
  border-radius: 20px;
}

.hero {
  height: 100vh;
  background: url('Untitled.png') center/cover no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  padding-top: 80px;
}

.hero .overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
}

.hero .content {
  position: relative;
  text-align: center;
  max-width: 800px;
}

.hero h1 {
  font-size: 2.5rem;
  margin-bottom: 30px;
}

.search-bar {
  display: flex;
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 30px;
  overflow: hidden;
  margin-bottom: 20px;
}

.search-bar input {
  flex: 1;
  padding: 15px;
  background: transparent;
  border: none;
  color: white;
  font-size: 1rem;
}

.search-bar button {
  padding: 15px 20px;
  background: transparent;
  border: none;
  cursor: pointer;
  color: white;
  font-size: 1.2rem;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
}

.tags span {
  padding: 8px 15px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  font-size: 0.9rem;
  cursor: pointer;
}

.tags span:hover {
  background: #00c16a;
}

footer {
  text-align: center;
  padding: 20px;
  background: #000;
  position: relative;
}
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', sans-serif;
  background-color: #121212;
  color: #fff;
}

/* HEADER */
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
  background: rgba(0, 0, 0, 0.6);
/* ✅ BASIC RESET */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', sans-serif;
  background-color: #121212;
  color: #fff;
}

/* ✅ HEADER */
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
  background: rgba(0, 0, 0, 0.6);
  position: fixed;
  width: 100%;
  top: 0;
  z-index: 100;
}

.logo {
  font-weight: 800;
  font-size: 1.5rem;
}

nav a {
  color: #ddd;
  margin: 0 10px;
  text-decoration: none;
  font-weight: 500;
}

nav a:hover {
  color: #fff;
}

.auth a {
  margin-left: 15px;
  text-decoration: none;
  font-weight: 600;
  color: white;
}

.auth .join {
  padding: 8px 15px;
  background-color: #222;
  border-radius: 20px;
}

.auth .upload {
  padding: 8px 15px;
  background-color: #00c16a;
  color: white;
  border-radius: 20px;
}

/* ✅ HERO SECTION */
.hero {
  height: 100vh;
  background: url('Untitled.png') center/cover no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  padding-top: 80px;
}

.hero .overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
}

.hero .content {
  position: relative;
  text-align: center;
  max-width: 800px;
}

.hero h1 {
  font-size: 2.5rem;
  margin-bottom: 30px;
}

/* ✅ SEARCH BAR */
.search-bar {
  display: flex;
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 30px;
  overflow: hidden;
  margin-bottom: 20px;
}

.search-bar input {
  flex: 1;
  padding: 15px;
  background: transparent;
  border: none;
  color: white;
  font-size: 1rem;
  outline: none;
}

.search-bar button {
  padding: 15px 20px;
  background: transparent;
  border: none;
  cursor: pointer;
  color: white;
  font-size: 1.2rem;
}

/* ✅ TAGS */
.tags {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
}

.tags span {
  padding: 8px 15px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  font-size: 0.9rem;
  cursor: pointer;
}

.tags span:hover {
  background: #00c16a;
}

/* ✅ FOOTER */
footer {
  text-align: center;
  padding: 20px;
  background: #000;
}

/* ✅ RESPONSIVE */
@media (max-width: 768px) {
  header {
    flex-direction: column;
  }
  nav {
    margin-top: 10px;
  }
  .hero h1 {
    font-size: 1.8rem;
  }
}

<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Music Is My Wolrd</title>
  <link rel="stylesheet" href="style.css" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
</head>
<body>
  <header>
    <div class="logo">Music Is My Wolrd</div>
    <nav>
      <a href="#">Explore</a>
      <a href="#">Photos</a>
      <a href="#">Illustrations</a>
      <a href="#">Music</a>
      <a href="#">Sound Effects</a>
      <a href="#">Videos</a>
      <a href="#">3D Models</a>
    </nav>
    <div class="auth">
      <a href="#" class="login">Log in</a>
      <a href="#" class="join">Join</a>
      <a href="#" class="upload">Upload</a>
    </div>
  </header>

  <section class="hero">
    <div class="overlay"></div>
    <div class="content">
      <h1>Royalty Free Music Downloads</h1>
      <div class="search-bar">
        <input type="text" placeholder="Search for music" />
        <button>🔍</button>
      </div>
      <div class="tags">
        <span>birthday</span>
        <span>halloween</span>
        <span>diwali</span>
        <span>autumn</span>
        <span>background music</span>
        <span>no copyright</span>
        <span>motivation</span>
        <span>phonk</span>
        <span>horror</span>
        <span>corporate</span>
        <span>hindi song</span>
      </div>
    </div>
  </section>

  <footer>
    <p>© 2025 Music Is My Wolrd — All rights reserved.</p>
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Music Is My Wolrd</title>
  <link rel="stylesheet" href="style.css" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
</head>
<body>
  <!-- Top Navigation -->
  <header>
    <div class="logo">Music Is My Wolrd</div>
    <nav>
      <a href="#">Explore</a>
      <a href="#">Photos</a>
      <a href="#">Illustrations</a>
      <a href="#">Music</a>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Music Is My Wolrd</title>
  <!-- CSS file -->
  <link rel="stylesheet" href="style.css" />
  <!-- Google font -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
</head>
<body>
  <!-- 🔸 HEADER / NAVIGATION -->
  <header>
    <div class="logo">Music Is My Wolrd</div>
    <nav>
      <a href="#">Explore</a>
      <a href="#">Photos</a>
      <a href="#">Illustrations</a>
      <a href="#">Music</a>
      <a href="#">Sound Effects</a>
      <a href="#">Videos</a>
      <a href="#">3D Models</a>
    </nav>
    <div class="auth">
      <a href="#" class="login">Log in</a>
      <a href="#" class="join">Join</a>
      <a href="#" class="upload">Upload</a>
    </div>
  </header>

  <!-- 🔸 HERO SECTION -->
  <section class="hero">
    <div class="overlay"></div>
    <div class="content">
      <h1>Royalty Free Music Downloads</h1>
      <div class="search-bar">
        <input type="text" placeholder="Search for music" id="searchInput"/>
        <button onclick="searchMusic()">🔍</button>
      </div>
      <div class="tags">
        <span onclick="searchTag('birthday')">birthday</span>
        <span onclick="searchTag('halloween')">halloween</span>
        <span onclick="searchTag('diwali')">diwali</span>
        <span onclick="searchTag('autumn')">autumn</span>
        <span onclick="searchTag('background music')">background music</span>
        <span onclick="searchTag('no copyright')">no copyright</span>
        <span onclick="searchTag('motivation')">motivation</span>
        <span onclick="searchTag('phonk')">phonk</span>
        <span onclick="searchTag('horror')">horror</span>
        <span onclick="searchTag('corporate')">corporate</span>
        <span onclick="searchTag('hindi song')">hindi song</span>
      </div>
    </div>
  </section>

  <!-- 🔸 FOOTER -->
  <footer>
    <p>© 2025 Music Is My Wolrd — All rights reserved.</p>
  </footer>

  <!-- JS file -->
  <script src="script.js"></script>
</body>
</html>
