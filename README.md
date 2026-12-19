# Review Paper dan GitHub: Sentiment Analysis of AI Adoption in Indonesian Higher Education Using Machine Learning and Transformer-Based Models (Happy-Syahrul-Ramadhan)
<table>
  <tr>
    <td><strong>Nama</strong></td>
    <td>Ismi Junita Rahmawati</td>
  </tr>
  <tr>
    <td><strong>NPM</strong></td>
    <td>1052600024</td>
  </tr>
  <tr>
    <td><strong>Mata Kuliah</strong></td>
    <td>Implementasi AI – Pertemuan 11 </td>
  </tr>
</table>


## Permasalahan
- Penggunaan AI di perguruan tinggi memunculkan beragam pendapat: ada yang mendukung, ada pula yang mengkhawatirkan risiko penyalahgunaan, ketergantungan berlebih, dan penurunan kemampuan berpikir kritis. Paper ini menganalisis sentimen opini mahasiswa Indonesia terhadap penggunaan AI di perguruan tinggi, dengan membandingkan dua pendekatan: machine learning klasik (TF-IDF dengan LightGBM, Random Forest, dan SVM) dan model deep learning berbasis Transformer (DistilBERT). Tujuannya melihat metode mana yang paling cocok untuk mengklasifikasikan sentimen tersebut. 
- Jenis data : Teks

## Referensi 
- Judul paper : Sentiment Analysis of AI Adoption in Indonesian Higher Education Using Machine Learning and Transformer-Based Models 
- Penulis & tahun : Happy Syahrul Ramadhan, Ahmad Sahidin Akbar, Karin Yehezkiel Sinaga, Luluk Muthoharoh, Ardika Satria, dan Martin Clinton Tosima Manullang (2026)
- Jurnal / konferensi : -
- DOI / link paper : https://doi.org/10.48550/arXiv.2604.27439 
- Repositori GitHub : https://github.com/Happy-Syahrul-Ramadhan/Sentiment-Analysis-of-AI-Transformation-in-Indonesian-Higher-Education/tree/main 

## Metode
Paper ini menggunakan dua pendekatan klasifikasi sentimen, yaitu Machine Learning klasik dan Deep Learning berbasis Transformer. Pendekatan klasik mengubah teks menjadi angka dengan TF-IDF, lalu mengklasifikasikannya dengan tiga model: LightGBM, Random Forest, dan SVM. Pendekatan Transformer memakai DistilBERT, versi ringan dari BERT yang mempelajari makna kata berdasarkan konteks kalimatnya lewat mekanisme self-attention. SVM dipilih karena mampu menangani data teks berdimensi tinggi secara efisien, sedangkan DistilBERT dipilih karena representasi kontekstualnya diharapkan lebih baik daripada TF-IDF yang hanya menghitung kemunculan kata.

## Alur Proses
1. Data:  2.295 sampel untuk klasifikasi biner (positif/negatif), yaitu 1.154 opini mahasiswa ditambah 1.141 data dari kamus leksikon positif-negatif. Kelasnya hampir seimbang (1.158 negatif, 1.137 positif).
2. Pra-pemrosesan : Lowercasing, penghapusan URL, mention, hashtag, tanda baca, dan spasi berlebih, diikuti normalisasi kata tidak baku dan karakter berulang.
3. Pemodelan:
- Machine Learning: TF-IDF(unigram dan bigram, di-fit hanya pada data latih), kemudian dilatih dengan LightGBM, Random Forest, dan SVM. Ketiganya dibandingkan berdasarkan akurasi validasi, dan SVM dipilih sebagai model terbaik untuk pengujian akhir. 
- Deep Learning: teks diproses oleh tokenizer DistilBERT menjadi input IDs dan attention mask (panjang maksimal 128) → fine-tuning distilbert-base-uncased (encoder enam lapis dengan kepala klasifikasi biner) → validasi dan pemilihan model terbaik berdasarkan F1-score validasi.
4. Evaluasi
- Model diuji menggunakan data uji yang terpisah dengan data latih
- Model dievaluasi dengan akurasi, presisi, recall, dan F1-score 
<table>
  <thead>
    <tr>
      <th align="left">Model</th>
      <th align="left">Approach</th>
      <th align="center">Val Accuracy</th>
      <th align="center">Test Accuracy</th>
      <th align="center">Test F1-Score</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">LightGBM</td>
      <td align="left">Machine Learning</td>
      <td align="center">57.35%</td>
      <td align="center">49.67%</td>
      <td align="center">48.46%</td>
    </tr>
    <tr>
      <td align="left">Random Forest</td>
      <td align="left">Machine Learning</td>
      <td align="center">62.25%</td>
      <td align="center">58.61%</td>
      <td align="center">56.48%</td>
    </tr>
    <tr>
      <td align="left">SVM</td>
      <td align="left">Machine Learning</td>
      <td align="center">87.25%</td>
      <td align="center">82.14%</td>
      <td align="center">82.14%</td>
    </tr>
    <tr>
      <td align="left">DistilBERT</td>
      <td align="left">Transformer-based Deep Learning</td>
      <td align="center">81.74%</td>
      <td align="center">84.78%</td>
      <td align="center">84.75%</td>
    </tr>
  </tbody>
</table>

## Kelebihan
- Paper ini memiliki pertanyaan penelitian yang jelas, yaitu membandingkan dua pendekatan untuk menganalisis sentimen mahasiswa Indonesia terhadap adopsi AI di perguruan tinggi.
- Paper menyajikan perbandingan berdampingan antara pendekatan klasik berbasis TF-IDF (SVM sebagai baseline) dan pendekatan Transformer (DistilBERT), sehingga pembaca mendapat gambaran sebelum beralih ke deep learning.
- Eksperimen memakai pembagian data latih, validasi, dan uji, dan TF-IDF hanya di-fit pada data latih untuk mencegah kebocoran data.
- Data hampir seimbang (1.158 negatif dan 1.137 positif), sehingga akurasi lebih bermakna sebagai ukuran kinerja.
- Waktu latih dilaporkan (SVM sekitar 0,21 detik, DistilBERT 22,8 menit), sehingga trade-off antara akurasi dan efisiensi terlihat.

## Keterbatasan 
- Pada paper memakai dua kelas sentimen, sehingga opini netral yang nyata ada dalam persepsi belum tercakup 
- Penelitian ini menggunakan DistilBERT  pada data berbahasa Indonesia. Model tersebut dilatih terutama pada teks bahasa Inggris, sehingga perbandingan dengan model khusus bahasa Indonesia seperti IndoBERT dapat memberi gambaran yang lebih lengkap. Penulis telah menyebut IndoBERT sebagai arah pengembangan selanjutnya.

## Insight
- Penggunaan dataset yang seimbang membuat skor lebih representatif. Dengan komposisi hampir 50:50 (1.158 negatif dan 1.137 positif), akurasi tidak mudah terdongkrak oleh kelas mayoritas, sehingga angka 82-85% lebih dapat dipercaya sebagai gambaran umum kemampuan model dibandingkan pada data yang timpang.
- Perbandingan menunjukkan trade-off yang jelas. Dengan menyajikan akurasi bersama waktu latih, paper membantu pembaca menimbang: selisih akurasi sekitar 2,6 poin dengan waktu latih yang jauh lebih besar. Pelajaran praktisnya, pemilihan model sebaiknya mempertimbangkan kebutuhan dan sumber daya, bukan hanya skor tertinggi. 
- DistilBERT, yang dilatih terutama pada teks Inggris, mencapai akurasi 84,78% pada teks Indonesia. Hasil ini mungkin disebabkan oleh datanya relatif mudah dikenali atau tokenisasi sub-kata membantu. Namun, model khusus bahasa Indonesia seperti IndoBERT berpotensi memahami kosakata dan ungkapan lokal dengan lebih baik, sehingga perbandingan keduanya akan menjadi langkah lanjutan yang menarik.  
- Paper menekankan perbandingan metode, sehingga tema dan alasan di balik opini mahasiswa belum dibahas. Analisis berbasis aspek (ABSA), yang juga disebut penulis sebagai arah pengembangan, dapat menjawab hal ini. Misalnya, kalimat "AI mempermudah tugas tetapi membuat malas" memuat sisi positif dan negatif sekaligus, yang tidak dapat ditangkap oleh satu label sentimen per kalimat.

## Uji Coba di Google Colab
Uji coba yang saya lakukan untuk Model Machine Learning yang terdapat pada notebook repositori, yaitu TF-IDF dengan Random Forest, SVM (LinearSVC), dan LightGBM. 
Data berjumlah 1.150 opini setelah 3 label kosong dibuang, dengan tiga kelas (positif, netral, negatif). Data dibagi 80:20 secara stratifikasi sehingga data uji berjumlah 230. 
Langkah yang dijalankan 
1. Membuka Notebook Github di Colab : https://colab.research.google.com/github/Happy-Syahrul-Ramadhan/Sentiment-Analysis-of-AI-Transformation-in-Indonesian-Higher-Education/blob/main/notebook/sentiment_analisis_about_AI_in_Academic.ipynb#scrollTo=3s6SsH0wQXCk
2. Muncul Error karena datanya tidak ada. Langka yang dilakukan sebagai berikut: 
<ol type="a">
  <li>
    <strong>Melakukan Clone Repository</strong>
    <pre lang="bash"><code>!git clone https://github.com/Happy-Syahrul-Ramadhan/Sentiment-Analysis-of-AI-Transformation-in-Indonesian-Higher-Education.git
%cd Sentiment-Analysis-of-AI-Transformation-in-Indonesian-Higher-Education</code></pre>
  </li>
  <li>
    <strong>Cek lokasi file data</strong>
    <pre lang="bash"><code>!ls data
!find . -name "*.xlsx"</code></pre>
  </li>
  <li>
    <strong>Ganti path alamat file data</strong>
    <pre lang="python"><code>df = pd.read_excel('data/data_ai.xlsx')
df.head()</code></pre>
  </li>
</ol>

Hasil Colab: 
<ul>
  <li>
    Tampilan Clone dan Alamat Data<br>
    <p><img width="349" height="274" alt="1" src="https://github.com/user-attachments/assets/fd1f1cbf-df1b-4d4f-8850-0309f29572a6" /></p>
  </li>
  <li>
    Tampilan Jumlah Data<br>
    <p><img width="259" height="145" alt="2" src="https://github.com/user-attachments/assets/38e2d380-f45c-452a-b69c-21bae35ba3d4" /></p>
  </li>
  <li>
    Hasil Akurasi Random Forest<br>
    <p><img width="212" height="239" alt="4" src="https://github.com/user-attachments/assets/b32e5b0e-64a4-459d-883a-62f808fe976d" /></p>
  </li>
    <li>
    Hasil Akurasi SVM<br>
    <p><img width="226" height="149" alt="5" src="https://github.com/user-attachments/assets/840a8feb-7212-4b51-83c7-ba19e8e9dc2e" /></p>
  </li>
    <li>
    Hasil Akurasi LightGBM<br>
    <p><img width="226" height="151" alt="6" src="https://github.com/user-attachments/assets/8c824d0a-bbbb-4735-9ef5-3d174e764c59" /></p>
  </li>
   </li>
    <li>
    K-Fold Cross-Validation<br>
    <p><img width="260" height="81" alt="3 " src="https://github.com/user-attachments/assets/8b132299-d9a8-4f44-8f23-4d51a4169c55" /></p>
  </li>
    </li>
    <li>
    Hasil Test Model<br>
    <p><img width="257" height="111" alt="7" src="https://github.com/user-attachments/assets/8bbd730a-f513-4c64-bae0-d8de5a872ebc" /></p>
  </li>
</ul>




## Sumber
1. Ramadhan, H. S., Akbar, A. S., Sinaga, K. Y., Muthoharoh, L., Satria, A., & Manullang, M. C. T. (2026). Sentiment analysis of AI adoption in Indonesian higher education using machine learning and Transformer-based models. arXiv. https://doi.org/10.48550/arXiv.2604.27439
2. Repositori : https://github.com/Happy-Syahrul-Ramadhan/Sentiment-Analysis-of-AI-Transformation-in-Indonesian-Higher-Education/tree/main 



