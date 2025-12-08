# WEB-SERVER-CRISAN-GROUP-OLS
Disusun untuk memenuhi tugas KKTJKT (Pak Asep)

# Disusun oleh:
- **Hudan Amirulloh J**
- **Ihsan Rahmat**
- **Septi Setiawati**
- **Wini Pebriyanti**

---

# 📌 Laporan Praktikum  
## **Pemasangan dan Konfigurasi OpenLiteSpeed (OLS) di Hosting Publik**

### **1. Pendahuluan**
OpenLiteSpeed (OLS) adalah web server modern yang dirancang untuk performa tinggi, konsumsi resource rendah, serta kompatibel dengan teknologi populer seperti PHP dan WordPress. Berbeda dari Apache atau Nginx, OLS menyediakan panel konfigurasi berbasis web yang memudahkan pengelolaan tanpa banyak perintah terminal.

Pada percobaan ini, OLS diimplementasikan menggunakan **hosting publik**, sehingga dapat diakses melalui domain dan jaringan internet secara langsung.

---

### **2. Tujuan**
- Menginstal dan mengonfigurasi OpenLiteSpeed pada server hosting publik  
- Menguji performa akses website melalui internet  
- Memahami perbedaan konfigurasi OLS dengan web server lain

---

### **3. Alat & Bahan**
| Perangkat / Tools | Keterangan |
|------------------|------------|
| Hosting Publik | Minimal 1 CPU, 1GB RAM |
| Domain / Subdomain | Untuk akses via internet |
| OpenLiteSpeed | Web server utama |
| SSH / Panel Hosting | Untuk konfigurasi server |
| Browser | Akses OLS Web Admin |

---

### **4. Langkah-Langkah Instalasi**

#### **A. Akses Server Hosting**
Masuk ke panel hosting atau SSH sesuai penyedia layanan.

```bash
ssh user@ip-server
````

#### **B. Instal OpenLiteSpeed**

Contoh instalasi (jika hosting mendukung command line):

```bash
sudo apt update
sudo apt install openlitespeed
```

#### **C. Akses Panel Administrator**

URL default:

```
http://IP-Server:7080
```

Login menggunakan credential bawaan atau yang dibuat saat instalasi.

---

### **5. Diagram Alur Server**

```mermaid
flowchart LR
A[Client] --> B[Internet]
B --> C[Server Hosting]
C --> D[OpenLiteSpeed]
D --> E[Website]
```

---

### **6. Hasil Pengujian**

* Website dapat diakses melalui domain publik
* Penggunaan RAM relatif rendah
* Response time lebih cepat dibanding Apache pada spesifikasi serupa

---

### **7. Video Install OpenLiteSpeed (OLS)**

https://drive.google.com/file/d/1JuWfC35CIiCHIr1qRBj9a5CY169aDjoq/view?usp=sharing

---

### **7. Kesimpulan**

OpenLiteSpeed merupakan solusi web server yang cepat, ringan, dan mudah dikonfigurasi. Instalasi pada hosting publik berhasil dan menunjukkan performa yang baik untuk website produksi maupun pembelajaran.
