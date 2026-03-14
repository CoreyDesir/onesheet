
<script setup lang="ts">
import {
  Dialog,
  DialogContent,
  DialogOverlay,
  DialogPortal,
  DialogTrigger,
} from 'radix-vue';
import ReleaseModal from './components/ReleaseModal.vue';
</script>

<template>
  <Dialog>
    <DialogTrigger as-child>
      <button class="toggle-modal-button">Show Release Announcement</button>
    </DialogTrigger>
    <DialogPortal>
      <DialogOverlay />
      <DialogContent>
        <ReleaseModal />
      </DialogContent>
    </DialogPortal>
  </Dialog>
</template>

<style scoped>
.toggle-modal-button {
  position: fixed;
  top: 20px;
  left: 20px;
  z-index: 1001;
  background-color: #1a73e8;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}
</style>
