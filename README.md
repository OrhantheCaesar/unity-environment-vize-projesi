# unity-environment-vize-projesi
Environment Design Blender-Unity
# Kül ve Kök (Ash & Root) - 3D Environment Design

## 📖 Proje Hakkında (About the Project)
"Kül ve Kök", doğanın insan yapımı soğuk taş blokları yavaşça ele geçirdiği, antik bir tapınağın kalbinde hayatta kalmayı başarmış kutsal bir ağacın etrafında şekillenen bir 3D çevre tasarımı (Environment Design) projesidir. 

Tasarımın temel çıkış noktası, gladyatör dövüşlerini andıran simetrik ve kapalı bir "Boss Arenası" yaratmaktır. Mekandaki loş ışıklandırma, havada asılı kalan ateşböceği/kıvılcım efektleriyle birleşerek oyuncuya epik bir savaş gerilimi hissettirmeyi hedefler. Merkezdeki devasa ağaç (Hero Asset), hem taktiksel bir siper hem de savaşın ana odak noktasıdır.

## 🛠️ Kullanılan Teknolojiler ve Araçlar
* **3D Modelleme & Optimizasyon:** Blender 4.4
* **Oyun Motoru & Sahne Kurgusu:** Unity 6
* **VFX (Görsel Efektler):** Unity Visual Effect Graph
* **Post-Processing:** Unity Global Volume (Bloom, Vignette, ACES Tonemapping, Color Adjustments)

## ⚙️ Teknik Özellikler (Features)
* **Özgün Modüler Kit Tasarımı:** Tüm sahne, Blender üzerinde sıfırdan modellenmiş 12'den fazla (çeşitli duvarlar, merdivenler, dikilitaşlar, dekoratif varil/kasalar vb.) modüler parçanın Unity içerisinde Grid ve Vertex Snapping ile birleştirilmesiyle kurgulanmıştır.
* **Sinematik Işıklandırma (Lighting):** Directional Light ile dramatik gölgeler oluşturulmuş, Point Light destekleriyle sahneye derinlik ve sıcak/soğuk renk kontrastları eklenmiştir.
* **Ölçeklendirme ve Asset Optimizasyonu:** Tüm 3D modellerin transform/scale değerleri oyun motoru standartlarına (1,1,1) uygun şekilde Blender'da optimize edilmiş ve doku bütünlüğü sağlanmıştır.
* **Atmosferik VFX:** Arenanın merkezindeki ağacın etrafında uçuşan partikül sistemleri (DustVFX) entegre edilerek sahneye dinamizm katılmıştır.

## 🚀 Kurulum ve İnceleme (Installation)
1. Bu repoyu bilgisayarınıza klonlayın veya "Download ZIP" seçeneği ile indirin: 
   ```bash
   git clone https://github.com/OrhantheCaesar/unity-environment-vize-projesi.git

2.  İndirdiğiniz klasörün içindeki .fbx uzantılı model dosyalarını, kendi Unity projenizdeki Assets klasörünün içine sürükleyip bırakın.

3.  Modeller (Scale: 1,1,1) motor standartlarına uygun olarak optimize edilmiştir, doğrudan sahneye (Scene) sürükleyerek kullanabilirsiniz.
---
## 🖼️Pafta

![Pafta Görseli](1.png)
[OrhanYiğit_B2303.0900.76_VizeProjesi_Pafta.pdf](https://github.com/user-attachments/files/26470418/OrhanYigit_B2303.0900.76_VizeProjesi_Pafta.pdf)

