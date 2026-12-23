<div align="center">

# 🖼️ pixel-by-pixel

**OpenCV ile bilgisayarlı görü öğrenme yolculuğum: pikselden nesne tespitine**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv&logoColor=white)
![Colab](https://img.shields.io/badge/Google%20Colab-ready-F9AB00?logo=googlecolab&logoColor=white)
![Notebooks](https://img.shields.io/badge/notebooks-13-brightgreen)

</div>

---

## 📌 Bu repo nedir?

Bu repoda **OpenCV Bootcamp** eğitiminde öğrendiğim konuları kendi notebook'larımla yeniden yazdım.
Her notebook bir konuyu **kendi görsellerim, kendi örneklerim ve Türkçe açıklamalarla** ele alıyor.
Kursun anlattıklarının üzerine kendi denemelerimi, karşılaştırmalarımı ve karşılaştığım sorunların çözümlerini ekledim.

**Odak alanım:** bilgisayarlı görü ve nesne tespiti.

---

## 📚 İçerik

| # | Notebook | Konular | Colab |
|---|----------|---------|:-----:|
| 01 | [Görüntü Okuma ve Renk Kanalları](01_reading_images_and_color_channels.ipynb) | Görüntü okuma ve `imread` bayrakları, `shape` / `dtype`, NumPy matrisi olarak görüntü, BGR ↔ RGB, kanalları ayırma/birleştirme, HSV | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/01_reading_images_and_color_channels.ipynb) |
| 02 | [Pikseller, Kırpma, Boyutlandırma, Çevirme](02_pixels_crop_resize_flip.ipynb) | Piksel erişimi, dilimleme ile kırpma, `resize` ve en-boy oranı, interpolasyon, `flip` | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/02_pixels_crop_resize_flip.ipynb) |
| 03 | [Görüntü Üzerine Çizim ve Yazı](03_image_annotation_basics.ipynb) | `line`, `circle`, `rectangle`, `putText`; tespit kutusu ve etiket çizme | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/03_image_annotation_basics.ipynb) |
| 04 | [Görüntü İyileştirme ve Maskeleme](04_image_enhancement_and_masking.ipynb) | Parlaklık, kontrast, `np.clip`; global, Otsu ve adaptif eşikleme; AND / OR / XOR / NOT, logo düzenleme | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/04_image_enhancement_and_masking.ipynb) |
| 05 | [Video Okuma ve Kaydetme](05_reading_and_writing_videos.ipynb) | `VideoCapture`, kare kare işleme, `VideoWriter`, codec ve fourcc, ffmpeg ile H.264 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/05_reading_and_writing_videos.ipynb) |
| 06 | [Belge Hizalama](06_document_alignment.ipynb) | ORB ile anahtar noktalar, Hamming mesafesi ile eşleştirme, RANSAC ile homografi, `warpPerspective` | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/06_document_alignment.ipynb) |
| 07 | [Panorama Oluşturma](07_panorama_stitching.ipynb) | Panorama adımları, `cv2.Stitcher`, durum kodları, zor fotoğraflarda yaşanan sorunlar | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/07_panorama_stitching.ipynb) |
| 08 | [HDR ve Ton Eşleme](08_hdr_and_tone_mapping.ipynb) | Dinamik aralık, MTB hizalama, Debevec tepki eğrisi, Drago / Reinhard / Mantiuk | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/08_hdr_and_tone_mapping.ipynb) |
| 09 | [Nesne Takibi](09_object_Tracking.ipynb) | OpenCV'nin hazır tracker'larıyla videoda nesne takibi | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/09_object_Tracking.ipynb) |
| 10 | [Nesne Takibi: SOT ve MOT](10_object_tracking_sot_mot.ipynb) | ViT ile tek nesne takibi, YOLO11 + ByteTrack ile çoklu takip, **güçlendirilmiş SOT** | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/10_object_tracking_sot_mot.ipynb) |
| 11 | [DNN ile Yüz Tespiti](11_face_detection_dnn.ipynb) | `cv2.dnn`, SSD (ResNet-10) ve YuNet yüz dedektörleri, OpenCV 4/5 uyumluluğu | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/11_face_detection_dnn.ipynb) |
| 12 | [Nesne Tespiti: SSD MobileNet v2](12_object_detection_ssd_mobilenet.ipynb) | TensorFlow modelini OpenCV ile çalıştırma, 80 COCO sınıfı, güven eşiğinin etkisi | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/12_object_detection_ssd_mobilenet.ipynb) |
| 13 | [İnsan Pozu Tahmini: OpenPose](13_openpose.ipynb) | Caffe modeli, 15 anahtar nokta, olasılık haritaları, iskelet çizimi | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Melikeda/pixel-by-pixel/blob/main/13_openpose.ipynb) |

> 💡 **Colab** butonuna tıklayarak her notebook'u kurulum yapmadan tarayıcıda çalıştırabilirsiniz.

---

## ✨ Kursun ötesinde eklediklerim

Notebook'larda temel konuların yanında kendi denemelerim ve çözümlerim de var:

- **Görselleri dosya indirmeden üretmek:** Damalı tahta ve logo gibi örnekleri NumPy ve OpenCV çizim fonksiyonlarıyla kendim oluşturdum.
- **Taşma (overflow) karşılaştırması:** `uint8` görüntülerde NumPy toplama ile `cv2.add` arasındaki farkı ve `np.clip` ile çözümünü gösterdim.
- **Hue kaydırmada doğru başa sarma:** OpenCV'nin 0–179 aralığında `% 180` ile renk çemberine uygun kaydırma.
- **Güçlendirilmiş tek nesne takibi:** Hazır tracker'ın hedefi kaybedip başka birine atlaması sorununu güven skoru, hareket tahmini ve renk histogramıyla çözdüm. Test videosunda **yanlış kişiyi takip ettiği kare sayısı 100'den 2'ye** indi.
- **OpenCV 5 uyumluluğu:** OpenCV 5, Caffe ve TensorFlow model okuyucularını kaldırdı. Notebook'lar bu durumu algılayıp gerekirse OpenCV 4'ü ayrı bir klasöre kurarak çalışıyor.

---

## 🛠️ Kullanılan araçlar

| Araç | Kullanım |
|---|---|
| **OpenCV** | Görüntü ve video işleme, DNN ile model çalıştırma |
| **NumPy** | Görüntüleri matris olarak işleme |
| **Matplotlib** | Görselleştirme |
| **Ultralytics (YOLO11)** | Nesne tespiti ve çoklu nesne takibi |
| **Google Colab** | Notebook'ları çalıştırma |

---

## ▶️ Çalıştırma

**Colab'da (önerilen):** Tablodaki **Open in Colab** butonuna tıklayın, ardından *Çalışma zamanı → Tümünü çalıştır*.
Notebook'lar gerekli model dosyalarını kendileri indirir. Görsel isteyen hücrelerde kendi resimlerinizi yükleyebilirsiniz.

**Kendi bilgisayarınızda:**

```bash
git clone https://github.com/Melikeda/pixel-by-pixel.git
cd pixel-by-pixel
pip install "opencv-python<5" numpy matplotlib jupyter
jupyter notebook
```

> ⚠️ DNN bölümlerindeki (11–13) Caffe ve TensorFlow modelleri **OpenCV 4** gerektirir. OpenCV 5 bu model formatlarını desteklemez.

---

## 🙏 Kaynak ve teşekkür

Bu konuları **[OpenCV University – OpenCV Bootcamp](https://opencv.org/course-opencv-python)** ücretsiz eğitiminde öğrendim.
Eğitimdeki Colab notebook'ları başlangıç noktası oldu. Bu repodaki notebook'lar ise kendi açıklamalarım, örneklerim ve eklemelerimle **yeniden yazılmıştır** ve kursun orijinal materyallerini içermez.

OpenCV University'nin diğer ücretsiz kurslarına [buradan](https://opencv.org/free-opencv-course) ulaşabilirsiniz.

Kullanılan hazır modeller kendi geliştiricilerine aittir: OpenCV DNN örnek modelleri, TensorFlow Object Detection Model Zoo (SSD MobileNet v2), OpenPose (CMU), Ultralytics (YOLO11), OpenCV Zoo (ViT tracker, YuNet).

---

## 👩‍💻 Hakkımda

**Melike Eda Külahcı**: Düzce Üniversitesi Bilgisayar Mühendisliği son sınıf öğrencisi.
Bilgisayarlı görü ve nesne tespiti üzerine çalışıyorum.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profil-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/KULLANICI_ADIN)
[![GitHub](https://img.shields.io/badge/GitHub-Melikeda-181717?logo=github&logoColor=white)](https://github.com/Melikeda)

⭐ Repoyu faydalı bulduysanız yıldız bırakmayı unutmayın!
