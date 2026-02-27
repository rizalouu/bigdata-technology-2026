# 📘 Praktikum Big Data Technology

**Nama Mahasiswa:** M. Rizal Kurniawan
**Prodi:** Teknologi Informasi
**Mata Kuliah:** Big Data Technology
**Dosen:** Muhayat, M.IT
**Project:** Big Data Project (MongoDB + PySpark + GitHub)

---

## 📌 Deskripsi Project

Project ini merupakan implementasi praktikum Big Data Technology yang mencakup:

* Setup environment Big Data
* Integrasi Python, Java, dan Apache Spark
* Koneksi ke MongoDB Cloud
* Struktur project Big Data
* Eksekusi Spark Job sederhana
* Simulasi Cloud Storage
* Version control menggunakan GitHub

Project ini bertujuan untuk memahami konsep dasar Big Data Processing menggunakan **PySpark** dan **MongoDB**.

---

## 🧱 Struktur Project

```
bigdata-project/
│
├── data/
├── cloud_storage/
├── scripts/
│   ├── test_mongo.py
│   └── simple_job.py
├── notebooks/
├── reports/
├── requirements.txt
└── README.md
```

---

## ⚙️ Teknologi yang Digunakan

* Python 3.10
* Java OpenJDK 17
* Apache Spark (PySpark)
* MongoDB Atlas
* Git & GitHub
* PowerShell (Windows)

---

## 🛠 Tahapan Praktikum

### 1. Setup Environment

* Install Python
* Install Java (OpenJDK)
* Install PySpark
* Konfigurasi environment variable

### 2. Setup MongoDB Cloud

* Membuat cluster MongoDB Atlas
* Membuat database
* Mengambil connection string
* Install pymongo

### 3. Test Koneksi MongoDB

**File:** `scripts/test_mongo.py`

```python
from pymongo import MongoClient

uri = "PASTE_CONNECTION_STRING_DI_SINI"

try:
    client = MongoClient(uri)
    print("Koneksi berhasil!")
    print(client.list_database_names())
except Exception as e:
    print("Koneksi gagal:", e)
```

Output sukses:

```
Koneksi berhasil!
['sample_mflix', 'admin', 'local']
```

---

### 4. Setup Cloud Storage (Simulasi)

Folder yang dibuat:

* `cloud_storage/`
* `data/`
* `notebooks/`
* `reports/`

---

### 5. Setup GitHub

* Inisialisasi repository
* Commit awal struktur project
* Push ke GitHub

---

### 6. Spark Job Sederhana

**File:** `scripts/simple_job.py`

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("SimpleJob") \
    .getOrCreate()

data = [("A", 10), ("B", 20), ("A", 30)]
columns = ["category", "value"]

df = spark.createDataFrame(data, columns)

df.groupBy("category").sum("value").show()

spark.stop()
```

**Command:**

```bash
py scripts/simple_job.py
```

**Output:**

```
+--------+----------+
|category|sum(value)|
+--------+----------+
|       A|        40|
|       B|        20|
+--------+----------+
```

---

## ✅ Hasil Praktikum

* Python terintegrasi dengan Spark
* SparkSession berhasil dibuat
* MongoDB berhasil terkoneksi
* Spark Job berhasil dieksekusi
* DataFrame berhasil diproses
* GroupBy dan agregasi sukses
* Environment Big Data berhasil dibangun

---

## 🎯 Kesimpulan

Praktikum ini berhasil membangun ekosistem Big Data sederhana berbasis:

* Cloud Database (MongoDB)
* Distributed Processing (Apache Spark)
* Data Processing Engine (PySpark)
* Version Control (GitHub)

Project ini menjadi dasar untuk pengembangan sistem Big Data yang lebih kompleks seperti:

* ETL Pipeline
* Data Warehouse
* Machine Learning
* Big Data Analytics
* Distributed System

---

## 📚 Catatan

Warning seperti:

* `winutils.exe not found`
* `native-hadoop library`

Merupakan kondisi normal pada Windows dan tidak mempengaruhi proses praktikum.

---

## 👨‍🎓 Identitas

**Nama:** M. Rizal Kurniawan
**Prodi:** Teknologi Informasi
**Universitas:** UIN Antasari
**Mata Kuliah:** Big Data Technology

---

✨ README ini dibuat sebagai dokumentasi resmi praktikum Big Data Technology.
