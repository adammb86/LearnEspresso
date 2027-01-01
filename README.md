# LearnEspresso

Demo pengujian tampilan Android (Java) dengan Espresso: memeriksa perubahan teks dan perpindahan halaman.

## Yang bisa dicoba

- Tekan **Ubah Text** untuk mengganti teks di layar.
- Tekan **Pindah Activity** untuk mengirim teks ke halaman kedua.

## Isi proyek

- `MainActivity.java`: halaman utama dengan kolom teks dan dua tombol
- `SecondActivity.java`: menampilkan teks yang dikirim
- `androidTest/.../MainActivityEspressoTest.java`: dua pengujian Espresso: perubahan teks dan perpindahan halaman

## Kebutuhan

- Android Studio 3.1 sampai Arctic Fox (2020.3.1), bisa diunduh dari [arsip Android Studio](https://developer.android.com/studio/archive)
- JDK 8
- Android SDK Platform 27
- Ponsel atau emulator Android 4.1 (API 16) ke atas

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/LearnEspresso.git
   ```

2. Buka foldernya di Android Studio, lalu pilih JDK 8 di **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
3. Tunggu sinkronisasi Gradle selesai, pilih emulator atau ponsel, lalu tekan **Run**.

Dari terminal, dengan JDK 8 dan perangkat yang sudah tersambung:

```bash
cd LearnEspresso
./gradlew installDebug
```

Di Windows, pakai `gradlew.bat installDebug`.

## Menjalankan pengujian

Untuk menjalankan pengujian Espresso, sambungkan emulator atau ponsel, lalu:

```bash
./gradlew connectedAndroidTest
```

Atau klik kanan `MainActivityEspressoTest` di Android Studio, lalu pilih **Run**.

## Catatan

- Proyek ini dibuat pada 2018 dengan Android Gradle Plugin 3.1.3. Android Studio yang lebih baru dari versi di atas meminta plugin itu diperbarui dulu, dan kodenya mungkin perlu disesuaikan.
