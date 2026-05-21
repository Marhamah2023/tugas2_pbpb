<!-- Bagian ini mengatur bagaimana halaman web akan terlihat oleh pengguna. -->
<template>
  <ion-page> 
    <ion-header> 
      <ion-toolbar color = "primary"> 
        <ion-title>Prakiraan Cuaca Jakarta</ion-title> 
      </ion-toolbar>
    </ion-header>

    <ion-content class = "ion-padding"> 
        <div v-if="loading" style="text-align:center;"> 
          <ion-spinner name="dots"></ion-spinner> 
          <p>memuat data cuaca...</p>
        </div>

        <ion-list v-else> 
          <ion-item v-for="(w, index) in weatherData" :key="index"> 
              <ion-label>
                <h2>{{ w.time }}</h2> 
                <p>suhu:{{ w.temperature_2m }}°C</p> 
              </ion-label>
          </ion-item>
        </ion-list>
    </ion-content>
  </ion-page>
</template>


<!-- Bagian ini mengatur data, proses mengambil data dari API, dan logika aplikasi -->
<script setup>
  import {ref, onMounted} from 'vue' //Mengambil fungsi ref (untuk membuat variabel yang reaktif) & onMounted (fungsi yang berjalan otomatis saat halaman pertama kali dimuat) dari library Vue.
  import axios from 'axios'

  const weatherData = ref([]) //variabel weatherData berupa array kosong
  const loading = ref(true)

  onMounted(async () => { //Fungsi bawaan Vue yang akan langsung dieksekusi secara otomatis
    try {
      //Mengirim perintah ke Axios untuk mengambil data cuaca
      const response = await axios.get('https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m')
      const times = response.data.hourly.time.slice(0,10) //Mengambil data array waktu dari hasil API
      const temps = response.data.hourly.temperature_2m.slice(0,10) //Mengambil data array suhu dari hasil API
      weatherData.value = times.map((t, i) => ({ //Menggabungkan array waktu dan suhu menjadi satu struktur objek baru menggunakan fungsi .map
        time: t,
        temperature_2m:temps [i]
      }))
    }catch(err) { //Blok ini akan berjalan hanya jika terjadi error pada proses try
      console.error('error fetching data', err) //Menampilkan pesan error
    } finally { //Blok yang akan selalu dijalankan di akhir
      loading.value = false //Mengubah nilai loading menjadi false. Ini akan menghilangkan spinner loading di template dan menampilkan daftar cuaca.
    }
  })
</script>

<!-- Bagian ini mengatur desain visual (CSS) -->
<style scoped>
  h2 {font-size: 20px; font-weight: bold;}
  p {margin: 0; color:blue;} 
  ion-item {margin-bottom: 8px; border-bottom: 1px solid aquamarine;} 
</style>