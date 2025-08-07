<template>
  <Form @submit="valid" class="form" :validation-schema="signupschema">
    <h2 class="form-title">Sign Up</h2>
    <div class="form-input1 inputs">
      <label for="username" class="label">Email :</label>
      <Field
        type="text"
        class="input"
        placeholder="Email"
        name="email"
        required
        autofocus
        :validate-on-input="true"
      />
      <error-message name="email"></error-message>
    </div>
    <div class="form-input3 inputs">
      <label for="password" class="label">Password :</label>
      <Field
        type="password"
        name="password"
        class="input"
        placeholder="pass"
        minlength="8"
        :validate-on-input="true"
      />
      <error-message name="password"></error-message>
    </div>

    <div class="form-input2 inputs">
      <label for="password" class="label">Confirm Password :</label>
      <Field
        type="password"
        name="confirmpassword"
        class="input"
        placeholder="Password"
        minlength="8"
        :validate-on-input="true"
      />
      <error-message name="confirmpassword"></error-message>
    </div>

    <button type="submit" class="form-submit">Sing Up</button>
  </Form>
</template>
<script>
import { Form, Field, ErrorMessage } from "vee-validate";
import * as yup from "yup";
export default {
  name: "AppSignup",
  components: {
    Form,
    Field,
    ErrorMessage,
  },
  data() {
    const signupschema = yup.object({
      email: yup
        .string()
        .required("please enter your email")
        .email("undifine email"),
      password: yup
        .string()
        .required("please enter your password")
        .min(8, "more than 8 chahracters"),
      confirmpassword: yup
        .string()
        .required("please confirm your password")
        .oneOf([yup.ref("password"),null], "aren't match"),
    });
    return {
      signupschema,
    };
  },
  methods: {
    valid(values) {
      console.log(values);
    },
  },
};
</script>
