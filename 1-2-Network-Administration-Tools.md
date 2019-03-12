Tools untuk analisis network :

– Wireshark : Wireshark/Ethereal merupakan salah satu dari sekian banyak tools Network Analyzer yang banyak digunakan oleh Network administrator untuk menganalisa kinerja jaringannya dan juga merupakan tools andalan Vaksinis (teknisi Vaksincom). Wireshark banyak disukai karena interfacenya yang menggunakan Graphical User Interface (GUI) atau tampilan grafis. Wireshark mampu menangkap paket-paket data/informasi yang berseliweran dalam jaringan yang kita “intip”. Semua jenis paket informasi dalam berbagai format protokol pun akan dengan mudah ditangkap dan dianalisa. Tools ini tersedia di berbagai versi OS, seperti Windows, Linux, Macintosh, dll.

– ARP : Address Resolution Protocol disingkat ARP adalah sebuah protokol dalam TCP/IP Protocol Suite yang bertanggung jawab dalam melakukan resolusi alamat IP ke dalam alamat Media Access Control (MAC Address). Ketika sebuah aplikasi yang mendukung teknologi protocol jaringan TCP/IP mencoba untuk mengakses sebuah host TCP/IP dengan menggunakan alamat IP, maka alamat IP yang dimiliki oleh host yang dituju harus diterjemahkan terlebih dahulu ke dalam MAC Address agar frame-frame data dapat diteruskan ke tujuan dan diletakkan di atas media transmisi (kabel, radio, atau cahaya), setelah diproses terlebih dahulu oleh Network Interface Card (NIC).

– Ettercap : Ettercap adalah network sniffer / interceptor / logger untuk Ethernet LAN. Mendukung pemeriksaan aktif dan pasif dari banyak protokol. Injeksi data dapat membangun koneksi dan melakukan penyaringan. Banyak modus sniffing dilaksanakan untuk memberikan bermacam-macam suite dan sangat lengkap.

– Snort : Snort merupakan sebuah intrusion detection system (IDS) yang bebas.

Snort adalah network IDS yang ringan dan mampu melaksanakan real-time analisis lalu lintas dan packet logging on IP networks. Hal ini dapat melakukan analisis protokol, melakukan pencarian/pencocokan dan dapat digunakan untuk mendeteksi berbagai serangan dan probe, seperti buffer overflows, dan stealth port scan.

– Windump/TCPDump : WinDump adalah port untuk platform Windows. TCPdump merupakan jaringan yang paling banyak digunakan sniffer / analyzer untuk UNIX. Windump sepenuhnya kompatibel dengan TCPdump dan dapat digunakan untuk melihat dan mendiagnosa lalu lintas jaringan menurut berbagai aturan.

 

Tools untuk melakukan scanning

– Nmap : Nmap (Network Mapper) merupakan salah satu tools eksplorasi jaringan, dan secara eksklusif menjadi salah satu andalan yang sering digunakan oleh administrator jaringan. Dengan Nmap kita dapat melakukan penelusuran ke seluruh jaringan dan mencari tahu service apa yang aktif pada port ydengan lebih spesifik. Nmap merupakan salah satu tools yang paling banyak digunakan untuk melakukan scanning jaringan dan terkenal sebagai tool yang multi platform, cepat dan ringan. Nmap berjalan pada semua jenis OS, baik mode console maupun grafis.

– Netcat: Netcat adalah fitur utilitas jaringan, yang membaca dan menulis data melalui koneksi jaringan, dengan menggunakan TCP / IP protokol. Hal ini dirancang untuk menjadi yang handal “back-end” tool yang dapat digunakan

secara langsung atau mudah didorong oleh program lain dan skrip. Pada saat yang sama, ini adalah jaringan kaya fitur debugging dan alat eksplorasi, karena dapat membuat hampir semua jenis sambungan yang akan Anda butuhkan dan memiliki beberapa menarik built-in kemampuan. Alat ini juga dapat digunakan sebagai port sniffer.

– Sam Spade : Sam Spade adalah multi network tools dengan banyak utilitas tambahan bahkan untuk spam. Termasuk utilitas seperti ping, whois, traceroute dan finger.

– NetscanTools Pro : Netscantools Pro adalah alat investigasi yang mengumpulkan informasi tentang internet atau LAN lokal pengguna, alamat IP, port, dan banyak jaringan lain yang lebih spesifik.

– Superscan : Superscan adalah port scanner yang menghubungkan yang berbasis TCP port ,pinger dan hostname resolver. Teknik asinkronisasi multithread membuat program ini sangat cepat dan fleksibel.

 Tools untuk memantau traffic jaringan

– Ntop: Ntop dalah tool untuk melihat traffic di network dan menampilkannya untuk kita dalam bentuk yang luar biasa hebat. NTOP sendiri diklaim sebagai tool network probing open source paling handal, setidaknya menurut saya  . Berbeda dengan program sejenis seperti cacti, MRTG, nagios, dan lainnya, NTOP lebih tenang dalam penyajian tampilan dan relatif enak dilihat tanpa opsi-opsi dan pilihan-pilihan fitur yang rumit. NTOP melakukan probing hampir sama dengan program top pada linux sehingga admin dapat melihat aktifitas network dengan mudahnya.

– Iptraf : IPTraf adalah monitor LAN yang ringan tetapi powerful. Ia mempunyai interface ncurses dan jalan di sebuah command shell. IPTraf memerlukan waktu untuk mengukur trafik yang diamati, dan lalu menampilkan berbagai statistik jaringan termasuk koneksi TCP dan UDP, ICMP dan informasi OSPF, arus trafik, IP checksum kesalahan, dan lebih banyak lagi. Sederhana untuk menggunakan program yang memakai sumber daya sistem minimal. Biarpun tidak menyimpan data sejarah, ia sangat berguna karena menampilkan laporan penggunaan seketika itu juga.

– Cacti : Cacti adalah sebuah front-end untuk RRDtool. Ia menyimpan seluruh informasi yang diperlukan untuk membuat grafik di sebuah database MySQL. Front-end ditulis di PHP. Cacti yang memelihara grafik, sumber data, dan mengatur pengumpulan data sebenarnya. Ada dukungann untuk tool SNMP, dan script yang di kustomisasi dengan mudah bisa ditulis untuk poll peristiwa jaringan apapun pun. Cacti bisa agak membingungkan untuk dikonfigurasi, tetapi setelah anda menyelesaikan membaca dokumentasi dan contoh, ia bisa memberikan grafik yang sangat mengesankan. Ada ratusan template untuk berbagai sistem yang ada di website cacti, dan program Cacti sedang di kembangkan dengan pesat.

– MRTG : MRTG (the Multi Router Traffic Grapher) Adalah aplikasi yang digunakan untuk memantau beban trafik pada link jaringan. MRTG akan membuat halaman HTML yang berisi gambar GIF yang mengambarkan trafik melalui jaringan secara harian, mingguan, bulanan dan tahunan. MRTG dibuat oleh Tobias Oetiker menggunakan Perl dan C    dan tersedia untuk sistim operasi UNIX dan Windows NT.

– Nagios: Nagios merupakan sebuah perangkat lunak yang sangat berguna dalam administrasi jaringan terutama jika jaringan yang dikelola memiliki ukuran yang cukup besar. Nagios memungkinkan seorang admin memastikan semua layanan berjalan baik hanya dengan menggunakan sebuah browser. Nagios merupakan sebuah daemon yang bisa diakses lewat browser.

# **Instalasi Tools**
  a. Ubuntu Server 16.04
  b. Intallasi Ubuntu Server 16.04 


Langkah pertama adalah memasukan DVD installer Ubuntu Server 16.04 kedalam komputer. Ubah setting bios anda supaya prioritas device boot memilih DVD lebih dulu dibandingkan harddisk. Apabila anda menggunakan VM, anda bisa menggunakan file iso yang sudah anda unduh tanpa harus menuliskan terlebih dahulu ke DVD.Beberapa sistem virtualisasi memiliki opsi tambahan untuk mengaktifkan file ISO yang sudah anda pilih agar dimount oleh VM.

1. Pilihan Installasi
2. Pilih Bahasa Untuk Intallasi
      Langkah berikutnya adalah pemilihan bahasa untuk instalasi. Kita akan menggunakan Bahasa Inggris untuk tutorial ini.
3. Pilihan Lokasi
      Menu selanjutnya adalah pemilihan lokasi. Karena Indonesia tidak ada di daftar utama saya akan memilih Other - Asia - Indonesia
4. Locale
      Pilihan berikutnya adalah Locale. Saya akan menggunakan locale English (US).
5. Konfigurasi Keyboard
      Menu berikutnya meminta kita untuk mengkonfigurasi keyboard. Kita meminta installer Ubuntu untuk tidak mendeteksi Keyboard yang kita gunakan dengan memilih No. Asal keyboard kita pilih English (US).Layout keyboard kita pilih English (US)
6. Deteksi Hardware
       Installer ubuntu melakukan deteksi hardware
7. Konfigurasi Hostname
      Sekarang kita akan mengkonfigurasi hostname untuk server Ubuntu kita. Anda bisa memasukkan nama yang akan anda gunakan untuk server ini.
8. Memasukkan Informasi User
      Sekarang kita akan memasukkan informasi user pertama di server Ubuntu kita. User pertama ini adalah akan memiliki akses setara root lewat sudo.

User ini bisa melakukan command apapun lewat sudo. 9. Nama Lengkap Pengguna
10. Username
11. Password
      Masukkan username yang akan anda gunakan. Anda bisa menggunakan username admin / administrator atau user lain.
12. Konfirmasi Password
13. Enkripsi Direktori Home
14. Konfigurasi Timezone
15. Partisi
Untuk partisi disk kita akan menggunakan seluruh disk yang dibantu oleh installer (guided) dan menggunakan LVM. Pilih Guided – Use entire disk and set up LVM -Pilih disk yang akan dipartisi.-yes-Masukkan space disk yang ingin anda gunakan untuk instalasi ini, saya menggunakan seluruh disk. Anda bisa memilih untuk menggunakan ukuran lebih kecil dari ukuran total disk anda jika dibutuhkan.- Yes
16. Konfigurasi Proxy
17. Log instalasi
18. Konfigurasi Update
19. Memilih Software Yang Akan Di Install
Anda bisa memilih berbagai macam group paket server untuk di install di server ini. Di tutorial ini kita hanya akan melakukan instalasi standard system utilities dan OpenSSH Server
20. Instalasi Boot Loader
21. Instalasi Selesai
Instalasi selesai, keluarkan DVD installer Ubuntu Server atau unmount ISO dari VM Ubuntu Server anda. Pilih continue.
installer akan melakukan kegiatan bersih-bersih file installer sebelum reboot.
22. Menu Boot Loader
Komputer akan boot dari harddisk setelah DVD / iso kita unmount. Anda bisa membiarkan menu boot loader untuk memilih opsi default.
23. Login Prompt Ubuntu Server 16.04 
# **Updating Instalasi dan Pemeriksaan**
Untuk Update package gunakan printah apt-get update