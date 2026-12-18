# Sıfırdan peşəkar AI mühəndisliyinə

**Başlanğıc: AI üzrə sıfır bilik. Son hədəf: modeli başa düşmək, öyrətmək, ölçmək və işlək AI sistemini arxitektura səviyyəsində müdafiə etmək.** Proqram mühəndisliyi təcrübən anlayışları atlamaq üçün yox, praktik tapşırıqların çətinliyini seçmək üçündür.

**Təklif olunan temp:** 24 həftə, həftədə 5–7 saat. Bu, təxminən 120–168 saatlıq proqramdır, peşəkarlıq zəmanəti deyil. Keçidi təqvim yox, tapşırığın nəticəsi müəyyən edir. İlk dərslər üçün kod tələb olunmur.

**Dərsin qaydası:** sadə izah → gündəlik nümunə → öz sözlərinlə izah → praktiki tapşırıq → nəticə yoxlaması. Eyni sual hər mərhələdə qalır: *Bu sistem hansı qərarı verir və düzgün işlədiyini necə bilirik?*

## 1–4-cü həftələr: AI-nin əlifbası

### 1. AI nədir və nə deyil?

**Mövzu:** Adi proqram, avtomatlaşdırma və AI arasındakı fərq. **Praktika:** Termostatla spam filtrini müqayisə et; üç gündəlik nümunəni izah et.

### 2. AI hansı hissələrə bölünür?

**Mövzu:** Yanaşmalar: qayda, axtarış və maşın öyrənməsi. Tətbiq sahələri: mətn, görüntü, səs, robotika. Bunlar eyni təsnifat deyil. **Praktika:** Şahmat, üz tanıma və səsdən mətnə nümunələrini iki ayrı meyara görə xəritələ.

### 3. Model nədir?

**Mövzu:** Giriş, çıxış və parametr. Model bütöv tətbiq deyil. AI → maşın öyrənməsi → dərin öyrənmə əlaqəsi. **Praktika:** Evin sahəsindən qiymət təxmin edən modeli əl ilə işə sal; giriş, parametr və çıxışı göstər.

### 4. Model necə öyrənir?

**Mövzu:** Məlumat, düzgün cavab (etiket), təlim və proqnoz. Nəzarətli, nəzarətsiz və mükafatla öyrənməyə giriş. **Praktika:** İki müxtəlif əmsalla qiymət təxmin et, səhvi hesabla. Hər üç öyrənmə növünə misal ver.

**Keçid meyarı:** AI, model və tətbiq arasındakı fərqi izah edir və nümunənin girişini, çıxışını və parametrini göstərirsən.

## 5–9-cu həftələr: ML və verilənlərin təməli

### 5. Verilənlər və statistika

**Mövzu:** Orta, median, yayılma, ehtimal, seçmə qərəzi, əlaqə və səbəb fərqi. **Praktika:** Sensor CSV-sində boşluqları, kənar qiymətləri və sinif balansını tap; təmizləmə qərarlarını yaz.

### 6. Riyaziyyat lazım olduğu qədər

**Mövzu:** Vektor, matris, ehtimal, törəmə və qradiyent; əvvəl şəkil və rəqəm, sonra düstur. **Praktika:** Bir proqnozun xətasını və əmsalın bir addım yenilənməsini əl ilə, sonra Python-da hesabla.

### 7. İlk klassik ML modelləri

**Mövzu:** Reqressiya rəqəm, təsnifat sinif proqnozlaşdırır; qərar ağacı və sadə müqayisə üsulu. **Praktika:** Sadə qayda, xətti model və ağacı eyni məlumatda müqayisə et.

### 8. Modeli düzgün sınaqdan keçirmək

**Mövzu:** Təlim, validasiya və test; məlumat sızması, həddən artıq öyrənmə; yanlış siqnalla qaçırılan nasazlıq arasındakı fərq. **Praktika:** Yekun testə toxunmadan həddi seç; nəticələri səhv cədvəli ilə izah et.

### 9. Zaman sıraları və anomaliyalar

**Mövzu:** Zamana görə bölmə, mövsümilik, rabitə itkisi və real nasazlıq; çoxlu etiket yoxdursa məhdudiyyətlər. **Praktika:** Saxta və ya icazəli sensor axınında hədd qaydası ilə anomaliya modelini yanlış siqnal və gecikməyə görə müqayisə et.

**Keçid meyarı:** Görmədiyi məlumatda modeli sadə qayda ilə ədalətli müqayisə edir, səhvləri izah edirsən.

## 10–12-ci həftələr: Dərin öyrənmə və dil modelləri

### 10. Neyron şəbəkəsi sıfırdan

**Mövzu:** Neyron, qat, aktivasiya, səhv funksiyası və xətanın şəbəkə üzrə geriyə hesablanması. **Praktika:** Kiçik bir şəbəkənin bir addımını əl ilə izlə; sonra sadə neyron şəbəkəsi öyrət.

### 11. Görüntü və zaman ardıcıllığı

**Mövzu:** Görüntüdə naxışların tapılması, ardıcıllıq və diqqət mexanizminə keçid; hazır modeldən öyrənməni davam etdirmək. **Praktika:** Sadə vizual qüsur təsnifatı qur və səhv etdiyi görüntüləri qruplaşdır.

### 12. Transformer və dil modeli

**Mövzu:** Token, sözün ədədi təsviri, diqqət və növbəti token proqnozu; kontekst və uydurma cavab. **Praktika:** Bir cümlənin hissələrə bölünməsini və diqqətin rolunu sadə nümunədə izah et; kiçik dil modeli sınağı qur.

**Keçid meyarı:** Kiçik şəbəkəni öyrədir və dil modelinin nəyi proqnozlaşdırdığını izah edirsən.

## 13–17-ci həftələr: AI tətbiqləri və qiymətləndirmə

### 13. Hazır modeli tətbiqə qoşmaq

**Mövzu:** Prompt, strukturlaşdırılmış cavab, API və lokal model seçimi; xərc, gecikmə, məxfilik. **Praktika:** Eyni JSON tapşırığını iki üsulla yerinə yetir; səhv cavabda tətbiqin nə etdiyini yoxla.

### 14. Sənədlə işləyən AI: RAG

**Mövzu:** Sənədi hissələrə bölmək, axtarış, uyğun hissəni modelə vermək və mənbə göstərmək. **Praktika:** Açıq texniki sənədlərdən köməkçi qur. Cavabsız, ziddiyyətli və adi sualları ayrıca sına.

### 15. Modeli uyğunlaşdırmaq

**Mövzu:** Prompt, RAG, əlavə təlim və sıfırdan təlim arasındakı fərq; adapterlə yüngül uyğunlaşdırma və daha az bitlə saxlama. **Praktika:** Kiçik açıq modeli dar bir tapşırığa uyğunlaşdır, dəyişiklikdən əvvəl və sonra eyni testdə ölç.

### 16. Alət işlədən AI

**Mövzu:** Modelin alət çağırması, icazə sərhədi, insan təsdiqi və təkrar əməliyyatın qarşısını alma. **Praktika:** Saxta sensor məlumatını yalnız oxuyan köməkçi qur; icazəsiz yazma istəyini rədd edən test əlavə et.

### 17. Peşəkar AI qiymətləndirməsi

**Mövzu:** Etiketli test dəsti, insan qiymətləndirməsi, avtomatik yoxlama, təhlükəli və aldadıcı girişlər. **Praktika:** Sənəd köməkçisi üçün mənbəyə uyğunluq, düzgün imtina, gecikmə və xərc üzrə buraxılış meyarı təyin et.

**Keçid meyarı:** Cavabın mənbəyə söykənməsini, etibarlı imtinanı, icazələri və xərci ayrı-ayrılıqda sınaqdan keçirirsən.

## 18–20-ci həftələr: İstehsal, arxitektura və rəhbərlik

### 18. İstehsala çıxarış və MLOps

**Mövzu:** Verilən və model versiyaları, təkrarlanan təlim, CI/CD, API, monitorinq, əvvəlki versiyaya qayıtmaq. **Praktika:** Modeli xidmət kimi çıxar; yeni versiyanı məhdud trafikdə yoxla; geriyə dönüş məşqi et.

### 19. AI arxitekturası və risk

**Mövzu:** Bulud və lokal seçim, yalnız lazım olan məlumat və icazə, qeydlərdə məxfilik, xidmət hədəfi və ehtiyat davranışı. **Praktika:** İki arxitekturanı xərc, gecikmə, keyfiyyət və riskə görə müqayisə edən qərar sənədi yaz.

### 20. AI texniki direktorluğu

**Mövzu:** Problem seçimi, komanda rolları, keyfiyyət meyarı, hazırlamaq və ya almaq qərarı, büdcə və insident məsuliyyəti. **Praktika:** 90 günlük layihə planı, komanda rolları, risk siyahısı və rəhbərlik üçün burax/ertələ qərarı hazırla.

**Keçid meyarı:** Xidmətin keyfiyyət göstəricisini, monitorinqini və nasazlıqda geri dönüşünü nümayiş etdirirsən.

## 21–24-cü həftələr: yekun layihə

**Layihə: sənaye avadanlığı üçün diaqnostika köməkçisi.** Açıq və ya saxta telemetriyadan qeyri-adi siqnalları seçən kiçik model və açıq təlimatlardan mənbəli cavab verən köməkçi. Sistem avadanlığa əmr göndərmir, operatora yalnız təklif verir.

1. **21-ci həftə:** Problemi, müqayisə üçün sadə qaydanı, test məlumatını və uğur həddini əvvəlcədən yaz.

2. **22-ci həftə:** Sensor modelini və sənəd köməkçisini qur. Hər hissəni ayrıca sına.

3. **23-cü həftə:** Xidmət kimi yerləşdir. Xərc və gecikməni ölç; sensor səssiz qaldıqda və model xidməti dayananda davranışı sına.

4. **24-cü həftə:** Demo, arxitektura sxemi, ölçmə nəticələri, risk siyahısı və geriyə dönüş planı ilə qərarını müdafiə et.

**Bitirmə meyarı:** Başqa mühəndis sistemi təkrar qura bilir; toxunulmamış testdə nəticəni göstərirsən; sadə qaydanın nə vaxt üstün olduğunu və nə vaxt buraxılışı dayandıracağını əsaslandıra bilirsən.

## Birinci dərsin nümunəsi: AI nədir?

İki sistemə bax. Birincisi temperatur 80°C-ni keçəndə həyəcan verir. Həddi mühəndis yazıb; bu nümunə adi avtomatlaşdırmadır. İkincisi əvvəlki sağlam və nasaz ölçülərdən nümunələr götürüb yeni ölçünü təxmin edir. Burada maşın öyrənməsi var. Amma bütün AI maşın öyrənməsi deyil: məsələn, şahmat proqramı mümkün gedişləri ağac üzrə axtara bilər.

**Mini tapşırıq:** Vaxtla yanan işıq, mümkün gedişləri axtaran şahmat proqramı və nümunələrdən öyrənən spam filtri. Hər birində sistemi nə idarə edir: əvvəlcədən yazılmış qayda, seçimlər üzrə axtarış, yoxsa verilənlərdən öyrənmə? Cavabı bir cümlə ilə əsaslandır.

**Yoxlama açarı:** İşıq → vaxt qaydası. Şahmat nümunəsi → mümkün gedişlərin axtarışı. Spam filtri → əvvəlki məktublardan öyrənmə. Növbəti dərs bu yanaşmaların AI xəritəsində yerini göstərir.
