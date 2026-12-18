# 🎒 Object Sentinel

**Gözetim kamerası görüntüsünde sahipsiz bırakılmış çanta ve eşyaları kendiliğinden bulan, sahibi geri dönünce alarmı söndüren bir görüntü işleme sistemi.**

Object Sentinel bir videoyu kare kare izler. Hareketsiz kalan nesneleri bulur, onları bırakan kişiyi takip eder ve nesne sahipsiz kalınca alarm üretir. Sahip sırtı dönük bile olsa geri döndüğünde onu tanır ve alarmı kapatır.

>
> Bu depo projenin **tanıtım sayfasıdır**; kaynak kodu içermez.

![Terk edilmiş çanta alarmı](images/alarm-video1.png)

---

## Ne işe yarar?

| Soru | Object Sentinel'in cevabı |
| --- | --- |
| Sahnede hareketsiz kalan bir şey var mı? | Arka plan modeli donmuş sahneye göre değişen ve yerinden kıpırdamayan nesneleri bulur. |
| Bu gerçekten bir eşya mı, yoksa ışık değişimi veya duran bir insan mı? | Yeni kenar, parlaklık farkı ve nesne dedektörü ile **doğrulanır**; sahte adaylar elenir. |
| Nesnenin sahibi kim, nerede? | Nesnenin yanında en uzun süre bulunan kişi sahip seçilir; görünümü re-ID modeliyle öğrenilir, kişi takip edilir ve görüş alanından çıkıp geri dönse bile tanınır. |
| Ne zaman alarm verilir? | Sahip uzaklaştıktan sonra nesne **5 saniye** sahipsiz kalırsa. |
| Sahip geri gelirse? | Derin öğrenme tabanlı kişi tanıma ile sahip, **sırtı dönükken bile** tanınır ve alarm söner. |

---

## Özellikler

### 🧭 Uçtan uca akış
Arka plan çıkarma, eşikleme, morfoloji, takip, doğrulama, sahip mantığı ve kişi tanıma tek bir hatta birleşir.

![Akış şeması](images/akis-semasi.png)

### 🌗 Işık değişimine dayanıklı arka plan
Sahne sakinleşince arka plan modeli donar, böylece bırakılan nesne arka plana karışıp kaybolmaz. Kameranın pozlaması veya lambalar aniden değişirse sistem bunu parlaklık basamağı olarak algılar ve modeli kısa süre yeniden öğretir.

![Işık değişimi](images/isik-degisimi.png)

### ✅ Sahte alarmları eleyen doğrulama
Boş bir masanın aydınlanması, duran bir insan ya da kalabalık nesne sayılmaz. Her aday şu ölçütlerden geçer:
- Arka planda olmayan **yeni kenar** oranı
- Arka plana göre **parlaklık farkı**
- **YOLOX** nesne dedektörü: insan ise elenir, çanta / sırt çantası / bavul ise kabul edilir
- Boyut, şekil ve görüntü kenarı kuralları

### 👤 Sahip takibi ve kişi tanıma
Sahip, nesnenin yakınında en uzun süre kalan kişidir; yabancılar yalnızca yanından geçer. Sahip ayrıldıktan sonra gelen biri sahip sayılmaz. Geri dönen kişi, sahibin görünümüyle çok kareli ortalama benzerlik üzerinden karşılaştırılır.

![Kişi tanıma benzerliği](images/reid-benzerlik.png)

### ⏱️ Örnek senaryo
Bir kişi çantasını koridorda bırakıp gidiyor, yaklaşık 18 saniye sonra sırtı dönük şekilde geri dönüyor.

![Zaman çizelgesi](images/zaman-cizelgesi.png)

---

## Alarm örnekleri

| | |
| --- | --- |
| ![Video 1](images/alarm-video1.png) | ![Video 7](images/alarm-video7.png) |
| ![Video 9](images/alarm-video9.png) | ![Video 10](images/alarm-video10.png) |
| ![Video 8](images/alarm-video8.png) | |

Kırmızı kutu ve çerçeve, **sahipsiz kalmış nesneyi** gösterir.

---

## Nasıl çalışır?

```
Video karesi
   │
   ├─► Arka plan modeli (MOG2) ── sahne sakinleşince donar, ışık basamağında yeniden öğrenir
   ├─► Eşikleme ► morfoloji ► kontur ► takip ── uzun süre sabit kalan "nesne adayı"
   ├─► Doğrulama (yeni kenar, kontrast, YOLOX) ── ışık / insan / kalabalık elenir
   ├─► Sahip seçimi ve takibi ── nesnenin yanında en uzun kalan kişi
   ├─► Sahip gitti ► 5 sn sahipsiz ► 🔴 ALARM
   └─► Sahip geri döndü (kişi tanıma) ► alarm söner
```

---

## Sonuçlar

Sistem, **hiçbir videoya özel ayar yapılmadan** 11 videoluk bir deneme kümesinde çalıştırılmıştır. Alarm kareleri tek tek gözle incelenmiştir.

| Durum | Sonuç |
| --- | --- |
| Gerçek terk edilmiş nesne bulunan videolar | **7 / 11** videoda alarm kareleriyle doğrulandı |
| Sahibin sırtı dönük geri dönüşü | Örnek videoda **67,5. saniyede** tanındı |
| Işık değişimli videolar | Parlaklık basamakları algılandı, sahte alarmlar elendi |
| Kalabalık istasyon sahnesi | Sahte alarm yok; ancak yalnızca dedektörün çanta dediği nesneler değerlendirildiği için hiç alarm da üretilmedi |

**Doğruluk hakkında not:** Videolar için nesne konumlarını gösteren bir referans etiket bulunmadığından kesinlik / duyarlılık gibi sayısal ölçütler hesaplanmadı. Değerlendirme görsel incelemeye dayanır.

### Bilinen sınırlar
- Kalabalık sahnelerde yalnızca dedektörün çanta / bavul olarak tanıdığı nesneler alarm verir.
- Sahibi geri tanıma eşiği tek bir videodaki ölçüme dayanır; benzer kıyafetli iki kişi karışabilir.
- Uzun bir nesne bazen iki kutuya bölünebilir.
- Ani ışık değişimi sırasında (yaklaşık iki saniye) takip kesilir.

---

## Kullanılan teknolojiler

Python · OpenCV (MOG2, morfoloji, Canny, kontur) · YOLOX nesne dedektörü · kişi yeniden tanıma (person re-ID) modeli · NumPy

Tamamı **işlemci üzerinde** çalışır, ekran kartı gerekmez (video 1 için yaklaşık 78 kare/sn).

---

## Kaynakça

- **Veri seti:** ABODA (Abandoned Object Dataset), Image and Machine Perception Lab, Academia Sinica. Deneme videoları bu veri setindendir; videolar bu depoya dahil değildir. http://imp.iis.sinica.edu.tw/ABODA/
- K. Lin, S.-C. Chen, C.-S. Chen, D.-T. Lin, Y.-P. Hung, "Abandoned object detection via temporal consistency modeling and back-tracing verification for visual surveillance," *IEEE Transactions on Information Forensics and Security*, 10(7), 1359–1370, 2015.

---

## Geliştirici

**Merve Özberk**

Yapay Zeka dersi ödevi olarak hazırlanmıştır.

Kaynak kod özel bir depoda tutulmaktadır. Deneme videoları bu depoya dahil değildir.
