<template>
  <div class="home">
    <div class="footer">
      <div class="subdiv">
        <h1 class="fs">Občianske združenie</h1>
        <h1 class="fs">Kolektiv @2020</h1>
      </div>
    </div>
    <div class="projekt">
      <div class="subdiv">
        <h1 class="ihrisko">
          Projekt Basketbalové
          <br />ihrisko
        </h1>
        <h1 class="ludia">
          „Ľudia vytvárajú miesta,
          <br />viac ako miesta vytvárajú ľudí.“
        </h1>
      </div>
    </div>
    <img class="child" src="../assets/baskethriste.jpg" alt="basketball court" />
  </div>
</template>

<script>
export default {
  name: "Home"
};
</script>

<style lang="scss" scoped>

.child {
  width: 100vw;
  height: 100vh;
  object-fit: cover;
}

.footer {
  position: absolute;
  bottom: 0;
  width: 100%;
  padding: 20px 0;
  background: linear-gradient(transparent, rgba(0,0,0,0.3));
  color: white;

  .subdiv {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 5px;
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

.projekt {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 90%;
  text-align: center;
  color: white;

  @media (min-width: 768px) {
    bottom: 15%;
    top: auto;
    left: auto;
    transform: none;
    width: 100%;
    text-align: left;
  }

  .subdiv {
    display: flex;
    flex-direction: column;
    gap: 20px;
    margin: 0 5%;

    @media (min-width: 768px) {
      flex-direction: row;
      justify-content: space-around;
      align-items: flex-end;
    }

    h1.ihrisko {
      font-size: 24px;
      font-weight: 800;
      line-height: 1.2;
      margin: 0;

      @media (min-width: 768px) {
        font-size: 2.5vw;
      }
    }

    h1.ludia {
      font-size: 16px;
      font-weight: 400;
      margin: 0;

      @media (min-width: 768px) {
        font-size: 1.5vw;
      }
    }
  }
}
</style>
