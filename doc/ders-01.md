# Dərs 1: AI nədir və nə deyil?

## Bu dərsdə nə öyrənirik?

Süni intellektlə (AI) adi avtomatlaşdırmanın fərqini görəcəyik. Dərsin sonunda üç nümunəyə baxıb sistemin nəticəyə necə gəldiyini öz sözlərimizlə izah edə biləcəyik. Bu dərsdə kod və riyaziyyat lazım deyil.

## Süni intellekt nədir?

Süni intellekt kompüterə tanıma, təxmin etmə, planlama və ya mətn yaratma kimi tapşırıqları yerinə yetirməyə imkan verən üsulların ümumi adıdır. AI tək bir proqram deyil. Məsələn, spamı tanıyan filtr və səsi yazıya çevirən sistem fərqli iş görür, amma hər ikisi AI üsullarından istifadə edə bilər.

Sistemin ağıllı görünməsi onun insan kimi düşündüyünü və ya dediklərinin həmişə doğru olduğunu göstərmir. AI sistemi də səhv edə bilər.

## Üç sadə nümunə

1. **Termostat: əvvəlcədən yazılmış qayda.** «Temperatur 20°C-dən aşağı düşərsə, qızdırıcını aç.» Nəticəni birbaşa verilmiş qayda müəyyən edir. Bu konkret nümunə adi avtomatlaşdırmadır.
2. **Şahmat proqramı: seçimlər üzrə axtarış.** Proqram mümkün gedişlərə və onlardan sonra baş verə biləcək vəziyyətlərə baxır, sonra daha sərfəli gedişi seçir. Belə seçim axtarışla edilə bilər; nümunələrdən öyrənmək mütləq deyil.
3. **Spam filtri: nümunələrdən öyrənmə.** Filtrə əvvəlcədən spam və normal kimi işarələnmiş məktublar göstərilir. O, bu nümunələrdən öyrəndiyi xüsusiyyətlərə əsasən yeni məktubun spam olub-olmadığını təxmin edir. Bu, maşın öyrənməsinə nümunədir.

Bunlar üç ayrı yanaşmadır; real sistem onları birləşdirə bilər. Məsələn, saat 09:00-da məktubları yoxlamağı başladan hissə avtomatlaşdırmadır. Məktubun spam olub-olmadığını nümunələr əsasında təxmin edən hissə isə AI ola bilər.

## AI harada tətbiq olunur?

| Sahə | Giriş | Nəticə |
| --- | --- | --- |
| Səsdən mətnə | Telefona dediyin sözlərin səs yazısı | Yazılı mətn |
| Zavodda keyfiyyət yoxlaması | Konveyerdəki məhsulun şəkli | Çat və ya cızıq ehtimalı |
| Kənd təsərrüfatı | Yarpağın şəkli | Ləkənin hansı xəstəliyə oxşaması |
| Sənaye və SCADA | Temperatur, vibrasiya və cərəyan ölçüləri | Qeyri-adi davranış barədə xəbərdarlıq |
| Səhiyyə | Rentgen təsviri | Həkimin diqqətini çəkə biləcək şübhəli sahə |

**Eyni SCADA işi, iki yanaşma.** «Temperatur 80°C-ni keçəndə xəbər ver» hazır qaydadır. Başqa sistem temperatur hələ həmin həddə çatmamış, bir neçə sensor göstəricisindəki dəyişikliklərə əsasən davranışın adi rejimdən fərqləndiyini göstərə bilər. Ancaq bir neçə ölçüyə baxmaq sistemi avtomatik AI etmir: həmin ölçülər yenə əl ilə yazılmış qaydalar əsasında da birləşdirilə bilər. Xəbərdarlıq nasazlığın sübutu deyil.

## AI, maşın öyrənməsi və neyron şəbəkələri

- **Süni intellekt (AI)** ən geniş anlayışdır. Öyrənən üsullarla yanaşı, şahmatda gedişlərin axtarılması kimi öyrənməyə əsaslanmayan üsulları da əhatə edə bilər.
- **Maşın öyrənməsi (Machine Learning, ML)** AI-nin bir qoludur: sistem nümunələrdən öyrənir. Qərar ağacı və neyron şəbəkəsi burada istifadə olunan müxtəlif model ailələridir.
- **Neyron şəbəkəsi (Neural Network)** maşın öyrənməsində istifadə olunan model ailələrindən biridir. Hər ML modeli neyron şəbəkəsi deyil; hər neyron şəbəkəsi də dərin deyil.
- **Dərin öyrənmə (Deep Learning)** çoxqatlı neyron şəbəkələri ilə öyrənmə yanaşmasıdır. GPT tipli dil modelləri buna nümunədir.

Bunlar inkişaf pillələri deyil, bir-birinə daxil olan anlayışlardır. **Mətn, görüntü, səs və robotika** isə üsul deyil, tətbiq sahələridir. «Necə işləyir?» sualı üsulu, «Harada istifadə olunur?» sualı tətbiq sahəsini soruşur.

[Redaktə edilə bilən draw.io diaqramı](../diagrams/ders-01-ai-xeritesi.drawio)

## Praktiki tapşırıq

Aşağıdakı sistemləri **hazır qayda**, **variantları axtarma** və ya **nümunələrdən öyrənmə** kimi ayır. Hər cavaba bir cümlə ilə səbəb yaz.

1. Saat 19:00-da avtomatik yanan işıq.
2. Bir neçə gediş irəlini yoxlayıb seçim edən şahmat proqramı.
3. Etiketlənmiş fotolardan öyrənib yeni fotoda pişik olub-olmadığını deyən sistem.

## Cavab açarı

1. **Hazır qayda.** Saatı insan təyin edib; sistem sadəcə qaydanı icra edir.
2. **Variantları axtarma.** Sistem mümkün seçimləri nəzərdən keçirir.
3. **Nümunələrdən öyrənmə.** Sistemin təxmini əvvəl gördüyü etiketlənmiş nümunələrə əsaslanır.

**Keçid meyarı:** Yeni bir sistem görəndə «Nəticəni hazır qayda müəyyən edir, sistem variantları axtarır, yoxsa nümunələrdən öyrənib?» sualını verə və cavabını əsaslandıra bilirsən.

**Növbəti dərs:** «AI hansı sahələri əhatə edir?» Yanaşmaları tətbiq sahələrindən ayıracağıq. Modelin nə olduğuna üçüncü dərsdə, necə öyrəndiyinə isə ondan sonra keçəcəyik.
