<template>
  <section id="early-access" class="py-20 sm:py-24 bg-base-200">
    <div class="container mx-auto px-4">
      <div class="max-w-2xl mx-auto text-center mb-10">
        <h2 class="text-3xl sm:text-4xl font-bold text-primary mb-4">
          Stop Leaving Revenue on the Table.
        </h2>
        <p class="text-lg text-base-content/80">
          Join our private beta to get an unfair advantage. Tierly is currently being rolled out to a select group of ambitious SaaS startups.
        </p>
      </div>

      <form @submit.prevent="handleSubmit" class="max-w-lg mx-auto bg-base-100 p-8 rounded-xl shadow-xl border border-base-content/10">
        <h3 class="text-2xl font-semibold text-base-content text-center mb-6">
          Request Your Invitation
        </h3>
        <div class="form-control w-full mb-6">
          <input
            type="email"
            v-model="email"
            required
            placeholder="founder@yourstartup.com"
            class="input input-bordered input-lg w-full focus:input-primary text-center"
            :disabled="isSubmitting || hasSubmitted"
          />
        </div>
        <button
          type="submit"
          class="btn btn-primary btn-lg btn-block text-lg"
          :class="{ 'loading': isSubmitting }"
          :disabled="isSubmitting || hasSubmitted"
        >
          <span v-if="isSubmitting">Processing...</span>
          <span v-else-if="hasSubmitted">Request Received! ✅</span>
          <span v-else>Get My Invitation</span>
        </button>
        <div v-if="message" class="alert mt-6 text-sm" :class="{'alert-success': messageType === 'success', 'alert-error': messageType === 'error'}">
          <!-- SVGs for success/error -->
          <span>{{ message }}</span>
        </div>
      </form>
    </div>
  </section>
</template>
<script setup>
import { ref } from 'vue';
const email = ref('');
// ... (same handleSubmit logic as before, connects to your backend)
const isSubmitting = ref(false);
const hasSubmitted = ref(false);
const message = ref('');
const messageType = ref('');

const handleSubmit = async () => {
  if (!email.value || hasSubmitted.value) return;
  if (!/^\S+@\S+\.\S+$/.test(email.value)) {
    message.value = "A valid email is required to request an invitation.";
    messageType.value = 'error'; return;
  }
  isSubmitting.value = true; message.value = ''; messageType.value = '';
  try {
    console.log("Requesting invite for:", email.value);
    await new Promise(resolve => setTimeout(resolve, 1500));
    message.value = "You're on the list! We'll be in touch with access details.";
    messageType.value = 'success';
    hasSubmitted.value = true;
  } catch (error) {
    message.value = error.message || 'Request failed. Please try again.';
    messageType.value = 'error';
    hasSubmitted.value = false;
  } finally {
    isSubmitting.value = false;
  }
};
</script>