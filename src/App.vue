<template>
  <div class="main" :class="{ rotate: showlogin }">
    <div class="shape shape-one"></div>
    <div class="shape shape-two"></div>
    <div class="toggles head-title">
      <div class="toggles-left" :class="{ rotate: showlogin }">
        <span>Sign Up</span>
      </div>
      <div class="toggle-border">
        <input type="checkbox" id="one" v-model="showlogin" />
        <label for="one">
          <div class="handle"></div>
        </label>
      </div>
      <div :class="{ rotate: showlogin }">
        <span class="toggles-right">Log In</span>
      </div>
    </div>
    <app-login v-if="showlogin"></app-login>
    <app-signup v-else></app-signup>
  </div>
</template>

<script>
import AppLogin from "./components/AppLogin.vue";
import AppSignup from "./components/AppSignup.vue";
export default {
  name: "App",
  components: {
    AppSignup,
    AppLogin,
  },
  data() {
    return {
      showlogin: false,
    };
  },
};
</script>

<style>
.main {
  transition: transform 0.6s ease;
  transform-style: preserve-3d;
  perspective: 1000px;
}

/* کلاس برای فعال‌سازی چرخش */
.rotate {
  transform: rotateY(180deg);
}
</style>
