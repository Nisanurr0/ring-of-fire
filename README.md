# ring-of-fire
Pasifik Ateş Çemberi (Ring of Fire) 2025 yılı M4.5+ USGS deprem verileri ve mekansal katmanlarını içeren GeoPackage veritabanı.
# Ring of Fire (Pasifik Ateş Çemberi) — 2025 Deprem Haritası

![Ring of Fire 2025 Deprem Haritası](ring_of_fire_2025.png)

> 📄 Haritanın yüksek çözünürlüklü PDF halini incelemek isterseniz [`ring_of_fire_2025.pdf`](ring_of_fire_2025.pdf) dosyasına göz atabilirsiniz.

Pasifik Ateş Çemberi (Ring of Fire) üzerindeki sismik hareketliliği görselleştirmek ve mekansal dağılımını incelemek için hazırladığım CBS çalışması. Depoda 2025 yılı boyunca meydana gelen 4.5 ve üzeri büyüklükteki (M4.5+) depremlerin derlendiği GeoPackage veritabanı ile final harita çıktıları yer alıyor.

## Çalışmada Neler Var?

* **`ring_of_fire_2025.png` / `.pdf`:** Pasifik'i merkeze alan Equal Earth Asia-Pacific (`EPSG:8859`) projeksiyonunda hazırlanmış, 7.0 ve üzeri depremlerin etiketlendiği harita çıktısı.
* **`ring_of_fire_share.gpkg`:** Çalışmada kullandığım tüm katmanları ve QGIS stil ayarlarını tek dosyada toplayan GeoPackage veritabanı:

| Katman / Tablo | Geometri | Ne İşe Yarıyor? |
| :--- | :--- | :--- |
| `usgs_2025_m45` | Nokta (`POINT`) | 1 Ocak – 31 Aralık 2025 tarihleri arasındaki M4.5+ USGS deprem kayıtları |
| `ocean_pacific_ready` | Çoklu Poligon (`MULTIPOLYGON`) | Pasifik Okyanusu çalışma alanı katmanı |
| `ne_50m_admin_0_countries` | Çoklu Poligon (`MULTIPOLYGON`) | Natural Earth 1:50m dünya ülkeleri sınırları |
| `layer_styles` | Tablo | QGIS üzerinde hazırladığım semboloji ve görünüm ayarları |

### Kullanılan Teknik Detaylar
* **Veri Kapsamı:** 2025 yılının tamamındaki M4.5+ depremler (USGS kataloğundan 7 Aralık 2026 tarihinde indirildi).
* **Projeksiyon:** Ham veriler `EPSG:4326` (WGS 84) koordinat sisteminde tutuluyor; harita görselleştirmesinde ise Pasifik kuşağını bölmeden gösterebilmek için **Equal Earth Asia-Pacific (`EPSG:8859`)** kullanıldı.
* **Öznitelikler:** Deprem büyüklüğü (`mag`), derinlik (`depth`), zaman (`time`) ve konum (`place`) bilgileri üzerinden sınıflandırma ve etiketleme yapıldı.

## Nasıl Kullanılır?

**QGIS veya ArcGIS Pro ile:**
`ring_of_fire_share.gpkg` dosyasını indirip doğrudan QGIS'e sürüklediğinizde tüm katmanlar kayıtlı sembolojisiyle birlikte otomatik olarak açılır.

**Python (GeoPandas) ile:**
Veriyi kod tarafında incelemek isterseniz:

```python
import geopandas as gpd

depremler = gpd.read_file("ring_of_fire_share.gpkg", layer="usgs_2025_m45")
print(f"Toplam kayıt: {len(depremler)}")
print(depremler[["time", "place", "mag", "depth"]].head())
```

## Veri Kaynakları
* **Deprem Verileri:** [USGS Earthquake Hazards Program](https://earthquake.usgs.gov/) *(Public Domain)*
* **Ülke ve Okyanus Sınırları:** [Natural Earth](https://www.naturalearthdata.com/) — 1:50m ölçekli vektör verileri *(Public Domain)*
