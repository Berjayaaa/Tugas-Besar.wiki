Nama Anggota: - M. Syawaluddin Putra Jaya (104)
                             - M. Fadil Ramadhan (109)
                             - Irwanto (114)

PREP CODE
Class RuangKelas
Private String nama Mendeklarasikan sebuah String untuk meletakkan sebuah inputan berupa huruf yang disebut varibel nama
Private String lokasi Mendeklarasikan sebuah String untuk meletakkan sebuah inputan berupa huruf yang disebut varibel lokasi
Private Double panjang Mendeklarasikan sebuah double untuk meletakkan sebuah inputan berupa angka yang disebut varibel panjang
Private Double lebarMendeklarasikan sebuah double untuk meletakkan sebuah inputan berupa angka yang disebut varibel lebar
Private int jmKursi Mendeklarasikan sebuah int untuk meletakkan sebuah inputan berupa angka yang disebut varibel jmKursi
Private int jmPintu Mendeklarasikan sebuah int untuk meletakkan sebuah inputan berupa angka yang disebut varibel jmPintu
Private int jmjendela Mendeklarasikan sebuah int untuk meletakkan sebuah inputan berupa angka yang disebut varibel jmJendela
Private int jmStopKontak Mendeklarasikan sebuah int untuk meletakkan sebuah inputan berupa angka yang disebut varibel jmStopKontak
Private String posStopKontak Mendeklarasikan sebuah String untuk meletakkan sebuah inputan berupa huruf yang disebut varibel posStopKontak
Private int jmKabelLCD mendeklarasikan sebuah int untuk  meletakkan inputan berupa angka yang di sebut variable jmKabelLCD
Private String konKabelLCD   Mendeklarasikan sebuah String untuk meletakkan sebuah inputan berupa huruf yang disebut varibel konKabelLCD
Private int jmLampu mendeklarasikan sebuah int untuk meletakkan inputan berupa angka yang di sebut variable jmLampu
Private int konLampu  mendeklarasikan sebuah int untuk meletakkan inputan berupa angka yang di sebut variable konLampu
Private String posLampu mendeklarasikan sebuah String untuk meletakkan sebuah inputan berupa huruf yang di sebut variable posLampu
Private int jmKipas mendeklarasikan sebuah int untuk meletakkan inputan berupa angka yang di sebut variable jmKipas
Private int konKipas mendeklarasikan sebuah int  untuk meletakkan inputan berupa angka yang di sebut variable konKipas 
Private String posKipas mendekrasikan sebuah String  untuk meletakkan inputan barupa huruf yang di sebut variable posKipas
Private int jmAC mendeklarasikan sebuah int untuk meletakkkan inputan berupa angka yang di sebut variable jmAC
Private String konAC mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable konAC
Private String posAC mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut posAC
Private int SSID  mendeklarasikan sebuah int untuk meletakkan inputan berupa angka yang di sebut variable SSID
Private int bandwidth mendeklarasikan sebuah int untuk meletakkan inputan berupa angka yang di sebut variable bandwidth
Private int jmCCTV mendeklarasikan sebuah int untuk meletakkan inputan berupa angka yang di sebut variable jmCCTV
Private int konCCTV mendeklarasikan sebuah int untuk meletakkan inputan berupa angka yang di sebut variable konCCTV
Private String posCCTV mendeklarasikan sebuah String untuk meletakkkan inputan berupa huruf yang di sebut variable posCCTV
Private String konLantai mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable konLantai
Private String konDinding mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable konDinding
Private String konAtap mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable konAtap 
Private String konPintu mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable konPintu
Private String konJendela mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable konJendela
Private String sirkulasiUdara mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable sirkulasiUdara
Private String pencahayaan  mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable pencahayaan
Private String kelembapan mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable kelembapan
Private String suhu mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable suhu
Private String kebisingan mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable kebisingan
Private String bau mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable bau
Private String kebocoran  mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable kebocoran
Private String kerusakan  mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable kerusakan
Private String keausan  mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable keausan
Private String kekokohan mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable kekokohan
Private String kunciPintu mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable kunciPintu
Private String kunciJendela mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable kunciJendela
Private String bahaya mendeklarasikan sebuah String untuk meletakkan inputan berupa huruf yang di sebut variable bahaya 
setNama() dan getNama() untuk merubah variabel di luar kelas yang hak aksesnya private(untuk mengakses varibel yang private)
public RuangKelas(String nama, String lokasi, String studi){
this.nama=nama;
this.lokasi=lokasi;
this.studi=studi;
Konstraktor yang digunakan untuk menentukan nilai awal
Data(String nama, String lokasi, String studi) untuk menginput data nilai awal
inputData () untuk menginput data nama kelas, lokasi kelas, program studi, panjang kelas, dan lebar kelas

hitungLuasRuang() menghitung luas ruang dengan mengalikan pangjang dengan lebar
hitungBentukRuang() untuk mengetahui bentuk ruang apakah persegi dengan cara mengetahui syarat apakah panjang sama dengan lebar, tetapi jika tidak sama maka ruang tersebut berbentuk persegi panjang
inputKursi() untuk menginput jumlah kursi dalam kelas
hitungRasioLuas() dengan cara membagikan antara luas dengan jumlah kursi, dengan syarat rasio harus lebih besar dari 0,5
inputPintuDanJendela() untuk menginput jumlah pintu, jumlah jendela didalam kelas
analisisPintuDanJendela() mengecek apakah jumlah pintu dan jendela sesuai syarat, pintu >=2 dan jendela>=1
inputKelistrikan() untuk memasukan inputan nilai dari jumlah stop kontak , jumlah stop kontak yang kondisi baik, dan input posisi stop kontak
analisisKelistrikan() mengecek jumlah stop kontak apakah >=4 / =4(baik) dan jika posisi di pojok ruang atau di dekat dosen
inputLCD () untuk menginput jumlah kabel LCD, beserta dengan kondisi dan posisi kabel LCD
analisisLCD()  mengecek LCD apakah sesuai dengan syarat yaitu apakah kabel lcd >= 1, apakah kabel lCD berfungsi dan apakah posisinya dekat dengan dosen
inputLampu untuk menginput jumlah lampu, kondisi lampu yang baik dan posisi lampu 
analisisLampu() mengecek apakah lampu sesuai dengan syarat berikut >=18, = 18 dalam kondisi baik, posisi berada di atas ruangan
inputKipasAngin() menginput jumlah kipas angin, kondisi kipas angin yang baik dan posisi kipas angin
analisisKipasAngin() mengecek apakah kipas anginn sesuai dengan syarat berikut >=2,=18 dalam kondisi baik dan posisinya berada di atas atap ruangan
inputAC() untuk menginput jumlah AC, kondisi AC, dan posisi letak AC
analisisAC() mengecek kondisi AC apakah sesuai dengan syarat berikut: jumlah >=1, dalam kondisi baik dan posisi di belakang atau di samping
inputInternet() untuk memilih SSID 1. Untuk UMMHotspot atau 2. Untuk SSID lain, dan menginput bandwidth bisa login apa tidak
analisisInternet() mengecek kondisi Internet sesuai SSID = UMM Hotspot, bisa login
inputCCTV() untuk menginput jumlah CCTV, kondisi CCTV dan Posisi dari CCTV
analisisCCTV() mengecek kondisi Sesuai CCTV = 2, Sesuai dalam kondisi baik = 2, Sesuai posisi = depan dan belakang
cetak() untuk menampilkan semua hasil analisis dari inputan di class  Sarana yang telah di masukkan
inputKebersihan() memasukkan data dari kondisi lantai 1. Bersih atau 2. Tidak, memasukan kondisi dinding 1. Bersih atau 2, tidak, memasukan kondisi pintu 1. Bersih atau 2. Tidak, dan kondisi jendela 1. Bersih atau 2. Tidak 
analisisKebersihan() mengecek kondisi apakah bersih
cetakKebersihan()  menampilkan semua hasil inputan dari class kebersihan
inputSirkulasiUdara() memasukkan kondisi sirkulasi udara 1. Lancar atau 2. Tidak lancar
analisisSirkulasiUdara() mengecek situasi apakah lancar
inputPencahayaan() memasukkan nilai pencahayaan
analisisPencahayaan() mengecek kondisi apakah sesuai dengan 250>= cahaya <=350
inputKelembapan() untuk memasukkan niai kelembapan
analisisKelembapan() mengecek kondisi  sesuai dengan 70>= lembab <=80
inputSuhu() untuk memasukkan inputan nilai suhu (angka)
analisiSuhu() mengecek kondisi apakah sesuai 25>= lembab<=35
cetakLingkungan() untuk mencetak hasil dari inputan class Lingkungan
inputKebisingan()  untuk menginput kebisingan 1. Bising atau 2. Tidak bising
analisisKebisingan() mengecek kondisi apakah tidak bising
inputBau() untuk memasukkan bau 1. Bau atau 2. Tidak bau
analisisBau() mengecek kondisi apakah tidak bau
inputKebocoran() untuk memasukkan apakah 1. Bocor atau 2. Tidak bocor
analisisKebocoran() mengecek kondisi apakah tidak bocor
inputKerusakan() memasukkan kerusakkan 1. Rusak atau 2. Tidak rusak
analisisKerusakan() mengecek kondisi apakah tidak rusak
inputKeausan() memasukkan keausan 1. Aus atau 2. Tidak aus
analisisKeausan() mengecek kondisi apakah tidak aus
cetakKenyamanan() untuk mengeluarkan hasil inputan dari class kenyamanan
inputkekokohan() untuk memasukkan kekokohan 1. Kokoh atau 2. Tidak kokoh
analisisKekokohan() mengecek kondisi apakah kokoh
inputKunciJendela() untuk memasukkan input kunci jendela 1. Ada atau 2. Tidak ada
analisisKunciJendela() mengecek kondisi apakah ada
inputKunciPintu() untuk memasukkan input kunci pintu 1. Ada atau 2. Tidak ada
analisisKunciPintu()mengecek kondisi apakah ada
inputKeamanan() memasukkan bahaya 1. Aman atau 2. Tidak aman
analisisKeamananRuang() mengecek kondisi apakah aman
cetakKeamanan() mengeluarkan output hasil dari inputan class Keamanan
main() tempat membuat object, input nilai atau isi dari variabel dan memanggil method-method pada kelas KontrolKelas




