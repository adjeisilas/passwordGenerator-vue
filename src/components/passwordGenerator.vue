<script setup>
import { ref } from 'vue'

const passwordLength = ref(12)
const includeUppercase = ref(true)
const includeLowercase = ref(true)
const includeNumbers = ref(true)
const includeSymbols = ref(true)
const generatedPassword = ref('')

const generatePassword = () => {
  const uppercaseChars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
  const lowercaseChars = 'abcdefghijklmnopqrstuvwxyz'
  const numberChars = '0123456789'
  const symbolChars = '!@#$%^&*()_+[]{}|;:,.<>?'

  let characters = ''
  if (includeUppercase.value) characters += uppercaseChars
  if (includeLowercase.value) characters += lowercaseChars
  if (includeNumbers.value) characters += numberChars
  if (includeSymbols.value) characters += symbolChars

  let password = ''
  for (let i = 0; i < passwordLength.value; i++) {
    const randomIndex = Math.floor(Math.random() * characters.length)
    password += characters[randomIndex]
  }
  generatedPassword.value = password
}
</script>
<template>
  <div class="password-generator">
    <h1 class="password-generator__title">Password Generator</h1>
    <label> Password Length:
      <input type="number" v-model="passwordLength" min="4" max="128" />
    </label>
    <br />
    <label>
      <input type="checkbox" v-model="includeUppercase" />
      Include Uppercase Letters
    </label>
    <br />
    <label>
      <input type="checkbox" v-model="includeLowercase" />
      Include Lowercase Letters
    </label>
    <br />
    <label>
      <input type="checkbox" v-model="includeNumbers" />
      Include Numbers
    </label>
    <br />
    <label>
      <input type="checkbox" v-model="includeSymbols" />
      Include Symbols
    </label>
    <br />
    <button @click="generatePassword">Generate Password</button>
    <p>Generated Password: {{ generatedPassword }}</p>
  </div>
</template>

<style scoped>
  .password-generator {
    max-width: 400px;
    margin: 0 auto;
    padding: 20px;
  }

  .password-generator__title {
    text-align: center;
  }
</style>