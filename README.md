/* ======= BASIC CONTAINER SETUP ======= */
.mini-nav-container {
  display: flex;
  max-width: 700px;
  width: 100%;
  background-color: #ffffff;
  border: 1px solid #ddd;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
  margin: 20px auto;
  font-family: Arial, sans-serif;
}

/* ======= SIDEBAR NAVIGATION ======= */
.mini-nav {
  width: 150px;
  background-color: #f0f0f0;
  border-right: 1px solid #ddd;
  display: flex;
  
  flex-direction: column;
}

.mini-nav a {
  padding: 12px;
  text-decoration: none;
  color: #333;
  font-weight: 500;
  border-bottom: 1px solid #e0e0e0;
  transition: background 0.3s, color 0.3s;
}

.mini-nav a:hover {
  background-color: #e5e5e5;
}

.mini-nav a.active {
  background-color: #ddd;
  color: #000;
}

/* ======= MAIN CONTENT AREA ======= */
.mini-content {
  flex: 1;
  padding: 20px;
  position: relative;
}

/* ======= PAGE SECTIONS ======= */
.mini-page {
  display: none;
  animation: fadeIn 0.4s ease;
}

.mini-page:first-of-type {
  display: block;
}

/* When the page is targeted by hash (anchor), display it */
.mini-page:target {
  display: block;
}

/* ======= ANIMATION ======= */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
