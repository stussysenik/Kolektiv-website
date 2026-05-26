<template>
  <div class="about">
    <div class="hero-container">
      <img class="child" src="../assets/team3.jpg" alt="team" />
      <div class="overlay"></div>
      <h1 class="hero">
        Veríme tomu, že viac ako sťažovat sa, je robit pre zmenu toho kvoli čomu sme nespokojni
      </h1>
    </div>
    <div class="content">
      <h1>O nás</h1>
      <p>
        Sme kolektív mladých ľudí so snahou robiť veci inak. Pre krajšie miesta, pre nás všetkých..
        Uvedomujeme si, že častokrát sú veci nedotiahnuté dokonca, alebo už rovno na pokraji zlyhania.
        Nechceme sa tomu prizerať, chceme konať. Veríme, že skrz projekty, ktoré budú slúžiť ľuďom a rozvoju
        miest sa vieme podieľať na skvalitnení verejných priestorov, životného prostredia, podpory kultúry
        aj umenia.
      </p>
      <br />
    </div>
    <div class="content">
      <p>
        Sme kolektív mladých ľudí so snahou robiť veci inak. Pre krajšie miesta, pre nás všetkých..
        Uvedomujeme si, že častokrát sú veci nedotiahnuté dokonca, alebo už rovno na pokraji zlyhania.
        Nechceme sa tomu prizerať, chceme konať. Veríme, že skrz projekty, ktoré budú slúžiť ľuďom a rozvoju
        miest sa vieme podieľať na skvalitnení verejných priestorov, životného prostredia, podpory kultúry
        aj umenia.
      </p>
      <br />
      <p>
        „Máme dve nohy,
        dve ruky,
        dve uši,
        dve oči
        a jedny ústa,
        to aby sme viac
        behali,
        tvorili,
        pozorovali
        a menej kecali.“
      </p>
      <br />
      <p>
        Na Slovensku žijeme veľmi radi a to aj napriek jeho nedostatkom. Sme presvedčení o tom, že byť
        spoločensky angažovaní je potrebné k vytvoreniu prostredia, kde sa nám môže žiť ešte lepšie ako
        doteraz. Ako mladí ľudia vnímame, že priestor na zlepšenie je vždy a aj mnoho malých krokov môže
        viesť k zmene.
      </p>
      <br />
      <p>
        Presne preto vznikol Kolektív. Najprv len ako myšlienka, neskôr nápad v našich hlavách a dnes už ako
        kolektív štyroch mladých ľudí spolupracujúcimi s mnohými dobrovoľníkmi. Sami neveríme koľko ľudí
        žijúcich na Slovensku nadchla naša myšlienka a ochotne priložili ruku k dielu. A to ešte oveľa skôr
        ako si vy čítate tieto riadky.
      </p>
      <h1 class="header">Náš tím tvoria dobrí ľudia:</h1>
    </div>
    <div class="flexbox">
      <div class="heads">
        <img src="../assets/head.png" class="head-img" />
        <h1>Martin Péchy</h1>
        <h1 class="jobs">riaditeľ & projektový manažér</h1>
      </div>
      <div class="heads">
        <img src="../assets/head.png" class="head-img" />
        <h1>Kristína Horinková</h1>
        <h1 class="jobs">kreatívny producent</h1>
      </div>
      <div class="heads">
        <img src="../assets/head.png" class="head-img" />
        <h1>Jakub Kofčák</h1>
        <h1 class="jobs">financie & sales</h1>
      </div>
      <div class="heads">
        <img src="../assets/head.png" class="head-img" />
        <h1>Bianka Barboričová</h1>
        <h1 class="jobs">marketing</h1>
      </div>
      <div class="heads">
        <img src="../assets/head.png" class="head-img" />
        <h1>Dominik Vrábeľ</h1>
        <h1 class="jobs">Komunikácia a HR</h1>
      </div>
      <div class="heads">
        <img src="../assets/head.png" class="head-img" />
        <h1>Lucia</h1>
      </div>
    </div>
    <div class="content">
      <h1>Dobrovolníci</h1>
      <p>
        Dominik Vrábeľ, Daniel Varga, Adam Fedor, Lea Hartmanová, Linda Flešarová, Marek Grega, Juraj Roman,
        Áron
        Kovács, Simona Vargová, Dajen Ručová, Patrik Pukan, Lucia Elečková, Katka Knappová
      </p>
    </div>

    <div class="footer">
      <div class="subdiv">
        <h1 class="fs">Občianske združenie</h1>
        <h1 class="fs">Kolektiv @2020</h1>
      </div>
    </div>
  </div>
</template>
<style lang="scss" scoped>
.about {
  padding-top: 0; // Fixed nav handles its own spacing
}

.hero-container {
  position: relative;
  width: 100%;
  height: 60vh;
  overflow: hidden;

  @media (min-width: 768px) {
    height: 100vh;
  }
}

.child {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.4);
}

.hero {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 90%;
  color: white;
  text-align: center;
  font-size: 24px;
  margin: 0;
  z-index: 2;

  @media (min-width: 768px) {
    font-size: 3vw;
    width: 80%;
  }
}

.content {
  padding: 40px 20px;
  max-width: 1200px;
  margin: 0 auto;

  @media (min-width: 768px) {
    padding: 60px;
  }
  
  h1 {
    font-size: 32px;
    margin-bottom: 20px;
  }
  
  p {
    font-size: 16px;
    line-height: 1.6;
    margin-bottom: 15px;
  }
}

.flexbox {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 30px;
  padding: 20px;

  .heads {
    width: 100%;
    max-width: 300px;
    text-align: center;
    
    h1 {
      font-size: 20px;
      margin-top: 15px;
    }
  }

  .head-img {
    width: 200px;
    height: 200px;
    object-fit: cover;
    border-radius: 50%;
  }
}

.jobs {
  font-size: 16px;
  font-weight: 400;
  color: #666;
}

.footer {
  padding: 40px 0;
  border-top: 1px solid #eee;

  .subdiv {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
    margin: 0 5%;

    @media (min-width: 768px) {
      flex-direction: row;
      justify-content: space-between;
    }
  }

  .fs {
    font-size: 14px;
    margin: 0;

    @media (min-width: 768px) {
      font-size: 1.5vw;
    }
  }
}
</style>