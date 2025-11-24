<template>
  <div class="card">
    <div class="image-placeholder">
      <img :src="buku.image" :alt="buku.judul" class="book-img">
    </div>

    <div class="card-body">
      <h3>{{ buku.judul }}</h3>
      <p class="price"> {{ formatRupiah(buku.harga) }}</p>

      <div class="status">
        <span v-if="buku.stok > 5" class="badge safe">Stok Aman</span>
        <span v-else-if="buku.stok > 0" class="badge warning">Sisa: {{ buku.stok }}</span>
        <span v-else class="badge danger">Habis</span>
      </div>

      <button @click="beliBuku" :disabled="buku.stok === 0" class="btn-beli">
        {{ buku.stok === 0 ? 'Stok Habis' : '+ Keranjang' }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'BookCard',
  props: {
    buku: Object
  },
  methods: {
    // Formatting data teks
    formatRupiah(angka) {
      return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR' }).format(angka);
    },
    beliBuku() {
      // event ke parent (App.vue)
      this.$emit('add-to-cart', this.buku);
    }
  }
}
</script>

<style scoped>
/* Interface */
.card {
  background: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s;
  display: flex;
  flex-direction: column;
}

.card:hover {
  transform: translateY(-5px);
}

.image-placeholder {
  height: 200px; /* Saya perbesar sedikit agar gambar lebih jelas */
  background-color: #e9ecef;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden; /* Mencegah gambar keluar dari kotak */
}

/* Class baru untuk mengatur gambar */
.book-img {
  width: 100%;
  height: 100%;
  object-fit: cover; /* Agar gambar mengisi kotak dengan rapi (crop) */
  /* Gunakan object-fit: contain; jika ingin gambar utuh tapi ada sisa space kosong */
}

.card-body {
  padding: 15px;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

h3 {
  font-size: 1.1rem;
  margin: 0 0 10px 0;
  color: #333;
  /* height: 50px; Hapus height fix jika judul panjang ingin turun ke bawah, atau biarkan jika ingin rapi */
}

.price {
  font-weight: bold;
  color: #0056b3;
  margin-bottom: 10px;
}

.status {
  margin-bottom: 15px;
}

.badge {
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 0.8rem;
  color: white;
}

.safe {
  background-color: #28a745;
}

.warning {
  background-color: #ffc107;
  color: black;
}

.danger {
  background-color: #dc3545;
}

.btn-beli {
  margin-top: auto;
  padding: 10px;
  background-color: #0056b3;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

.btn-beli:hover:not(:disabled) {
  background-color: #004494;
}

.btn-beli:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}
</style>