<template>
  <div id="app">
    <div id="nav">
      <router-link to="/">
        <img class="main-logo" src="../src/assets/navbar/kolektiv.svg" alt="kolektiv logo" />
      </router-link>
      <div class="nav-icons">
        <a href="https://www.facebook.com/kolektiv.sk/">
          <img class="icons icon-1" src="../src/assets/navbar/facebook.svg" alt="facebook" />
        </a>
        <a href="https://www.linkedin.com/company/kolekt%C3%ADv/">
          <img class="icons icon-2" src="../src/assets/navbar/linkedin.svg" alt="linkedin" />
        </a>
        <a href>
          <img class="icons icon-3" src="../src/assets/navbar/instagram.svg" alt="instagram" />
        </a>
        <a href="mailto:kolektiv@gmail.com">
          <img class="icons icon-4" src="../src/assets/navbar/email.svg" alt="email" />
        </a>
        <a @click="$router.go(-1)" class="close" v-if="menuPage()">X</a>
        <router-link to="/menu" v-else>
          <img class="icons menu" src="../src/assets/navbar/menu.svg" alt="menu" />
        </router-link>
      </div>
    </div>
    <router-view />
  </div>
</template>
<script>
export default {
  methods: {
    menuPage() {
      if (this.$route.path == "/menu") {
        return true;
      } else {
        return false;
      }
    }
  }
};
</script>

<style lang="scss">
$mainLogoHeight: 18%;
$mainLogoWidth: 13%;
// $footerFontSize:
// $paragraphFontSize
// $headingFontSize

@font-face {
  font-family: "Poppins";
  src: url("../src/assets/Poppin/Poppins-Regular.woff2") format("woff2"),
    url("../src/assets/Poppin/Poppins-Regular.woff") format("woff");
  font-weight: normal;
  font-style: normal;
  font-display: swap;
}

#app {
  font-family: "Poppins", Helvetica, Arial, sans-serif;
  color: black;
  margin: 0;
  padding: 0;
  overflow-x: hidden;

  a {
    font-weight: bold;
    color: white;
    text-decoration: none;
  }
}

#nav {
  position: fixed; // Changed from absolute to fixed for better accessibility
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 15px 5%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: rgba(0, 0, 0, 0.4); // Added background for legibility
  backdrop-filter: blur(5px); // Added blur for a modern look
  transition: background 0.3s ease;

  &:hover {
    background: rgba(0, 0, 0, 0.6);
  }

  .main-logo {
    width: 120px;
    height: auto;
    
    @media (min-width: 768px) {
      width: 180px;
    }
  }

  .nav-icons {
    display: flex;
    align-items: center;
    gap: 15px;

    @media (min-width: 768px) {
      gap: 25px;
    }
  }

  .icons {
    width: 20px;
    height: 20px;
    filter: invert(100%);
    transition: 0.5s ease;

    @media (min-width: 768px) {
      width: 25px;
      height: 25px;
    }

    &:hover {
      box-shadow: 1px 1px #373737, 2px 2px #373737, 3px 3px #373737,
        4px 4px #373737, 5px 5px #373737, 6px 6px #373737;
      transform: translateX(-3px);
    }
  }

  .close {
    color: white;
    font-size: 30px;
    cursor: pointer;

    @media (min-width: 768px) {
      font-size: 40px;
    }
  }
}
</style>
