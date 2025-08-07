<template>
  <div class="flip-back">
    <Form @submit="login" class="form" :validation-schema="loginschema">
      <h2 class="form-title">Login Here</h2>

      <div class="form-input1 inputs">
        <label for="email " class="label">Email:</label>
        <Field
          type="text"
          class="input"
          id="email"
          placeholder="Email"
          name="email"
          autofocus
          :validate-on-input="true"
        />
        <p>
          <error-message name="email"></error-message>
        </p>
      </div>

      <div class="form-input2 inputs">
        <label for="password" class="label">Password :</label>
        <Field
          type="password"
          class="input"
          id="password"
          placeholder="Password"
          name="password"
          minlength="8"
          :validate-on-input="true"
        />
        <error-message name="password"></error-message>
      </div>

      <button type="submit" class="form-submit">Log In</button>
    </Form>
  </div>
</template>

<script>
import { Form, Field, ErrorMessage } from "vee-validate";
import * as yup from "yup";
export default {
  name: "AppLogin",
  components: {
    Form,
    Field,
    ErrorMessage,
  },
  data() {
    const loginschema = yup.object({
      email: yup
        .string()
        .required("please enter your email")
        .email("undifine email"),
      password: yup
        .string()
        .required("please enter your password")
        .min(8, "more than 8 chahracters"),
    });
    return {
      loginschema,
    };
  },
  methods: {
    login(values) {
      console.log(values);
    },
  },
};
</script>

<style scoped>
.flip-back {
  transform: rotateY(180deg);
  backface-visibility: hidden;
}
</style>
