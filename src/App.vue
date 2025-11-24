<script setup></script>

<template>
  <div id="app">
    <HeaderBar title="SITTA - Universitas Terbuka" />

    <main class="container">

      <div class="row">
        <div class="col-products">
          <div class="search-wrapper">
            <input type="text" v-model="keyword" placeholder="🔍 Cari Judul Buku..." class="search-input" />
            <p class="search-info" v-show="keyword">Hasil pencarian: "{{ keyword }}"</p>
          </div>

          <div class="grid-container">
            <BookCard v-for="item in filteredBooks" :key="item.id" :buku="item" @add-to-cart="handleAddToCart" />

            <div v-if="filteredBooks.length === 0" class="empty-state">
              <p>Buku tidak ditemukan.</p>
            </div>
          </div>
        </div>

        <div class="col-sidebar">

          <div class="cart-card">
            <h2>🛒 Keranjang Belanja</h2>

            <ul v-if="keranjang.length > 0">
              <li v-for="(item, index) in keranjang" :key="index" class="cart-item">
                <span>{{ item.judul }}</span>
                <strong>{{ formatRupiah(item.harga) }}</strong>
              </li>
              <hr>
              <li class="total-row">
                <span>Total:</span>
                <span class="total-price">{{ formatRupiah(totalHarga) }}</span>
              </li>
            </ul>
            <p v-else class="text-muted">Keranjang masih kosong.</p>
          </div>

          <div class="form-card" v-show="keranjang.length > 0">
            <h3>Data Pemesan</h3>
            <form @submit.prevent="prosesPesanan">
              <div class="form-group">
                <label>Nama Mahasiswa:</label>
                <input type="text" v-model.trim="form.nama" required>
              </div>

              <div class="form-group">
                <label>NIM:</label>
                <input type="number" v-model.number="form.nim" required>
              </div>

              <button type="submit" class="btn-checkout">Checkout Pesanan</button>
            </form>
          </div>

        </div>
      </div>

    </main>
  </div>
</template>

<script>
// Import Components
import HeaderBar from './components/HeaderBar.vue'
import BookCard from './components/BookCard.vue'

export default {
  name: 'App',
  components: {
    HeaderBar,
    BookCard
  },
  data() {
    return {
      keyword: '',
      // Poin 1.2: Array Data
      bukuList: [
        { id: 1, judul: 'Pemrograman Web ', harga: 150000, stok: 10, image: '/img/buku1.png' },
        { id: 2, judul: 'Metodologi Penelitian', harga: 120000, stok: 3, image: '/img/buku2.png' },
        { id: 3, judul: 'Basis Data', harga: 135000, stok: 7, image: '/img/buku3.png' },
        { id: 4, judul: 'Komunikasi Bisnis', harga: 110000, stok: 0, image: '/img/buku4.png' },
        { id: 5, judul: 'Keamanan Jaringan', harga: 125000, stok: 5 , image: '/img/buku5.png'},
        { id: 6, judul: 'Tata Kelola TI', harga: 95000, stok: 12, image: '/img/buku6.png' },
      ],
      keranjang: [],
      form: {
        nama: '',
        nim: ''
      }
    }
  },
  // Poin 1.4: Computed Properties
  computed: {
    filteredBooks() {
      return this.bukuList.filter(book => {
        return book.judul.toLowerCase().includes(this.keyword.toLowerCase());
      });
    },
    totalHarga() {
      return this.keranjang.reduce((acc, item) => acc + item.harga, 0);
    }
  },
  methods: {
    formatRupiah(angka) {
      return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR' }).format(angka);
    },
    handleAddToCart(buku) {
      if (buku.stok > 0) {
        this.keranjang.push(buku);
        buku.stok--; // Mengurangi stok visual
      }
    },
    prosesPesanan() {
      // Validasi sederhana
      if (this.form.nama && this.form.nim) {
        alert(`Terima kasih ${this.form.nama} (NIM: ${this.form.nim})\nPesanan Anda senilai ${this.formatRupiah(this.totalHarga)} sedang diproses.`);
        // Reset form dan keranjang
        this.keranjang = [];
        this.form.nama = '';
        this.form.nim = '';
        window.location.reload(); // Simulasi refresh
      }
    }
  },
  // Poin 1.5: Watchers (Minimal 2)
  watch: {
    // Watcher 1: Memantau jumlah item di keranjang
    keranjang: {
      handler(val) {
        console.log(`Keranjang update: ${val.length} item`);
        if (val.length >= 5) {
          alert("Peringatan: Anda memesan banyak buku, pastikan saldo cukup!");
        }
      },
      deep: true
    },
    // Watcher 2: Memantau keyword pencarian
    keyword(newVal) {
      console.log(`User sedang mencari: ${newVal}`);
    }
  }
}
</script>

<style>
/* Global & Layout CSS */
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background-color: #f8f9fa;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.row {
  display: flex;
  gap: 30px;
  flex-wrap: wrap;
}

.col-products {
  flex: 2;
}

.col-sidebar {
  flex: 1;
  min-width: 300px;
}

.search-wrapper {
  margin-bottom: 20px;
}

.search-input {
  width: 100%;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
  box-sizing: border-box;
}

.grid-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
}

/* Sidebar Styles */
.cart-card,
.form-card {
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  margin-bottom: 20px;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px dashed #eee;
  font-size: 0.9rem;
}

.total-row {
  display: flex;
  justify-content: space-between;
  margin-top: 15px;
  font-weight: bold;
  font-size: 1.1rem;
}

/* Form Styles */
.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: 600;
}

.form-group input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  box-sizing: border-box;
}

.btn-checkout {
  width: 100%;
  padding: 12px;
  background-color: #28a745;
  color: white;
  border: none;
  border-radius: 5px;
  font-weight: bold;
  cursor: pointer;
}

.btn-checkout:hover {
  background-color: #218838;
}

/* Responsiveness */
@media (max-width: 768px) {
  .row {
    flex-direction: column-reverse;
  }
}
</style>

<style scoped></style>
