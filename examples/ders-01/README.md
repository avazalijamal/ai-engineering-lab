# Dərs 1: Eyni nasos, iki yanaşma

Bu, kodsuz nümunədir. Ölçülər uydurmadır və real avadanlıq üçün texniki hədd deyil.

| Vaxt | Temperatur | Vibrasiya (mm/s) | Cərəyan (A) |
| --- | ---: | ---: | ---: |
| 10:00 | 64 °C | 2 | 6 |
| 10:10 | 68 °C | 4 | 7 |
| 10:20 | 73 °C | 7 | 9 |

**Adi avtomatlaşdırma.** Yeganə qayda «temperatur 80 °C-ni keçsə, xəbər ver»dirsə, heç bir sətirdə xəbərdarlıq yaranmır.

**Maşın öyrənməsi ilə yanaşma.** Məlumatdan öyrədilmiş sistem temperaturu, vibrasiyanı və cərəyanı bir yerdə qiymətləndirə bilər. 10:20-dəki ölçülər sağlam iş rejimində görülən ölçülərdən fərqlidirsə, onu qeyri-adi kimi işarələyə bilər. Bu nəticə avtomatik verilmir: sistemin əsl proqnozu hansı nümunələri gördüyündən və necə sınaqdan keçirildiyindən asılıdır.

**Özünü yoxla:** Mühəndis «vibrasiya 6 mm/s-i keçsə, xəbər ver» qaydasını özü yazsa, sistem maşın öyrənməsi istifadə etmiş sayılırmı?

**Cavab:** Xeyr. Həddi insan yazıb; bu, yenə hazır qaydadır. Qeyri-adi siqnalın özü də nasosun xarab olduğunu sübut etmir.

[Dərs qeydi](../../doc/ders-01.md) · [AI kateqoriyalarının diaqramı](../../diagrams/ders-01-ai-xeritesi.drawio)
