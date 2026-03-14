
<script setup lang="ts">
import { ref } from 'vue';

const isEditing = ref(false);

const web3 = ref({
  walletConnect: 'Walletconnect',
  beacon: 'Beacon',
});

const release = ref({
  version: 'v0.9.11',
  date: 'Nov, 2024',
});

const visit = ref({
  title: 'To Download Visit our Website',
  url: 'https://www.greenery.finance',
});

const changelog = ref([
  'Window height adjusted to better suit smaller screens;',
  'Fixed most invalid characters in dialogs when installed through Snapcraft',
  'Fixed Tezos Domains, Domain resolution',
]);

const highlights = ref(['Encryption of all exporting assets']);

const newCurrencies = ref([
  'Terra Classic',
  'Solana',
  'The Graph',
  'Quant',
  'Render',
]);

const releaseNotes = ref([
  'Terms printed to the bottom of an invoice when exported;',
  'Quota options have been changed to 25%, 50%, and 95%',
  'History page filtering has been updated',
]);

const identity = ref(['Unstoppable Domains', 'Tezos Domains', 'Ethereum Name Service']);

const nextEpisode = ref(['PGP Style Encryption', 'Additional Currencies', 'UX/UI Cleanup']);

const downloads = ref([
  {
    name: 'Homebrew',
    command: 'brew --cask install greenery',
  },
  {
    name: 'Chocolatey',
    command: 'choco install greenery',
  },
  {
    name: 'Snapcraft',
    command: 'sudo snap install --beta greenery',
  },
]);
</script>

<template>
  <div class="modal-content-container">
    <button class="edit-button" @click="isEditing = !isEditing">
      {{ isEditing ? 'Done' : 'Edit' }}
    </button>

    <div class="grid-container">
      <div class="grid-item web3">
        <h2>Web3</h2>
        <template v-if="isEditing">
          <input v-model="web3.walletConnect" />
          <input v-model="web3.beacon" />
        </template>
        <template v-else>
          <p>{{ web3.walletConnect }}</p>
          <p>{{ web3.beacon }}</p>
        </template>
      </div>

      <div class="grid-item visit">
        <template v-if="isEditing">
          <input v-model="visit.title" />
          <input v-model="visit.url" />
        </template>
        <template v-else>
          <h2>{{ visit.title }}</h2>
          <p>{{ visit.url }}</p>
        </template>
        <img src="/logo.png" alt="Website Preview" class="laptop-image" />
      </div>

      <div class="grid-item new-currencies">
        <h2>New Currencies</h2>
        <div class="currency-list">
          <template v-for="(currency, index) in newCurrencies" :key="index">
            <input v-if="isEditing" v-model="newCurrencies[index]" />
            <span v-else>{{ currency }}</span>
          </template>
        </div>
      </div>

      <div class="grid-item changelog">
        <h2>Changelog</h2>
        <ul>
          <li v-for="(item, index) in changelog" :key="index">
            <textarea v-if="isEditing" v-model="changelog[index]"></textarea>
            <span v-else>{{ item }}</span>
          </li>
        </ul>
      </div>

      <div class="grid-item social">
        <a href="https://twitter.com/greeneryfinance" target="_blank">@greeneryfinance</a>
      </div>

      <div class="grid-item highlights">
        <h2>Highlights</h2>
        <ul>
          <li v-for="(item, index) in highlights" :key="index">
            <input v-if="isEditing" v-model="highlights[index]" />
            <span v-else>{{ item }}</span>
          </li>
        </ul>
      </div>

      <div class="grid-item release-info">
        <img src="/Greenery_Finance_Logo.png" alt="Greenery Finance Logo" class="logo" />
        <div class="release-text">
          <template v-if="isEditing">
            <input v-model="release.date" />
            <input v-model="release.version" />
          </template>
          <template v-else>
            <span>{{ release.date }}: {{ release.version }}</span>
          </template>
        </div>
      </div>

      <div class="grid-item download-title">
        <h1>Download</h1>
      </div>

      <div class="grid-item release-notes">
        <h2>Release Notes</h2>
        <ul>
          <li v-for="(item, index) in releaseNotes" :key="index">
            <textarea v-if="isEditing" v-model="releaseNotes[index]"></textarea>
            <span v-else>{{ item }}</span>
          </li>
        </ul>
      </div>

      <div class="grid-item identity">
        <h2>Identity</h2>
        <ul>
          <li v-for="(item, index) in identity" :key="index">
            <input v-if="isEditing" v-model="identity[index]" />
            <span v-else>{{ item }}</span>
          </li>
        </ul>
      </div>

      <div class="grid-item next-episode">
        <h2>Next Episode</h2>
        <ul>
          <li v-for="(item, index) in nextEpisode" :key="index">
            <input v-if="isEditing" v-model="nextEpisode[index]" />
            <span v-else>{{ item }}</span>
          </li>
        </ul>
      </div>

      <div class="grid-item downloads">
        <div v-for="(item, index) in downloads" :key="index" class="download-item">
          <h3>{{ item.name }}</h3>
          <input v-if="isEditing" v-model="downloads[index].command" />
          <p v-else>{{ item.command }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.modal-content-container {
  position: relative;
}

.edit-button {
  position: absolute;
  top: -30px;
  right: 0px;
  background: #4CAF50;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
}

.grid-container {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: auto;
  gap: 20px;
}

.grid-item {
  background: rgba(255, 255, 255, 0.9);
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

h1,
h2,
h3 {
  margin-top: 0;
  color: #1a73e8;
}

input,
textarea {
  width: 100%;
  padding: 8px;
  margin-bottom: 10px;
  border-radius: 4px;
  border: 1px solid #ccc;
  box-sizing: border-box;
}

textarea {
  min-height: 80px;
  resize: vertical;
}

.web3 {
  grid-column: 1;
}

.visit {
  grid-column: 2 / span 2;
  text-align: center;
}

.new-currencies {
  grid-column: 4;
}

.changelog {
  grid-column: 1;
  grid-row: 2;
}

.social {
  grid-column: 2;
  grid-row: 2;
  text-align: center;
}

.highlights {
  grid-column: 4;
  grid-row: 2;
}

.release-info {
  grid-column: 2 / span 2;
  grid-row: 3;
  display: flex;
  align-items: center;
  justify-content: center;
}

.download-title {
  grid-column: 3 / span 2;
  grid-row: 3;
  text-align: center;
}

.release-notes {
  grid-column: 1;
  grid-row: 4;
}

.identity {
  grid-column: 2;
  grid-row: 4;
}

.next-episode {
  grid-column: 3;
  grid-row: 4;
}

.downloads {
  grid-column: 4;
  grid-row: 4;
}

.logo {
  width: 80px;
  margin-right: 20px;
}

.laptop-image {
  width: 80%;
  margin-top: 15px;
}

.currency-list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.currency-list span {
  background: #e0e0e0;
  padding: 5px 10px;
  border-radius: 5px;
}

.download-item {
  margin-bottom: 15px;
}

.download-item h3 {
  margin-bottom: 5px;
}
</style>
