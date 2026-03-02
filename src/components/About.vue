<template>
  <div id="about">
    <br>
    <div id="header">
      <h1>Who we are</h1>
    </div>
    <ul>
      <li><figure><img src="../assets/logo.png" width="100"><figcaption>Lead Architect</figcaption></figure></li>
      <li><figure><img src="../assets/logo.png" width="100"><figcaption>Senior Developer</figcaption></figure></li>
      <li><figure><img src="../assets/logo.png" width="100"><figcaption>Frontend Engineering</figcaption></figure></li>
    </ul>
    <ul>
      <li><figure><img src="../assets/logo4.png" width="100"><figcaption>Logic Operations</figcaption></figure></li>
      <li><figure><img src="../assets/logo4.png" width="100"><figcaption>Geospatial Data Specialist</figcaption></figure></li>
      <li><figure><img src="../assets/logo4.png" width="100"><figcaption>Infrastructure Lead</figcaption></figure></li>
    </ul>
    <ul>
      <router-link to="/" id="back">Back to Home</router-link>
    </ul>
  </div>
</template>

<script>
</script>

<style>

  #about{
    height: auto;
  }

  h1{
    font-weight: normal;
  }

  img {
    border-radius: 8px;
  }

  ul {
    list-style-type: none;
    padding: 0;
  }
  li {
    display: inline-block;
    margin: 0 10px;
  }
</style>
