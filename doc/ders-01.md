# Dərs 1: Süni intellekt nədir və nə deyil?

Bu dərsin məqsədi AI-ni adi avtomatlaşdırmadan ayırmaq, əsas anlayışları düzgün kateqoriyaya yerləşdirmək və AI-nin proqnozu ilə sistemin verdiyi qərarın niyə eyni şey olmadığını görməkdir. Başlamaq üçün kod və riyaziyyat lazım deyil.

## 1. Süni intellekt və avtomatlaşdırma

**Süni intellekt (Artificial Intelligence, AI)** kompüter sistemlərinin tanıma, təxmin, axtarış, planlama və mətn yaratma kimi tapşırıqları yerinə yetirməsi üçün istifadə olunan yanaşmaların geniş sahəsidir. AI tək bir proqram, bir model və ya insan kimi düşünmə zəmanəti deyil. Sistem doğru görünən cavab verib yenə də səhv edə bilər.

- **Adi avtomatlaşdırma (rule-based automation):** Termostat «20°C-dən aşağıdırsa, qızdırıcını aç» qaydasını icra edir. Həddi insan seçib. Bu konkret sadə qaydanı avtomatik işlətmək öz-özlüyündə AI sayılmır.
- **Öyrənməyə əsaslanmayan AI üsulu (non-learning-based AI method):** Şahmat proqramı mümkün gedişləri axtarır, gələcək vəziyyətləri qiymətləndirir və gediş seçir. Qaydalar və qiymətləndirmə əvvəlcədən verilibsə, sistem oyun nümunələrindən öyrənmədən də işləyə bilər. Bəzi müasir şahmat sistemləri axtarışı öyrənilmiş qiymətləndirmə ilə birləşdirir.
- **Öyrənməyə əsaslanan üsul (learning-based method):** Spam filtri əvvəlki, işarələnmiş məktublardan izlər öyrənir və yeni məktubun spam olub-olmadığını təxmin edir. Bu, **maşın öyrənməsidir (Machine Learning, ML)**.

**Açar sual:** Sistem hazır qaydanı icra edir, variantları axtarır, verilənlərdən öyrənir, yoxsa bunları birləşdirir?

## 2. AI harada tətbiq olunur?

- **Səsin mətnə çevrilməsi (speech-to-text):** Giriş səs yazısıdır, çıxış yazılı mətndir.
- **Görüntünün təhlili (computer vision):** Zavod kamerasının şəklində çat və ya cızıq ehtimalını göstərmək. Şübhəli məhsulu operator yoxlaya bilər.
- **Kənd təsərrüfatı:** Yarpaq şəklindən ləkənin hansı xəstəliyə oxşadığını təxmin etmək. Bu, avtomatik diaqnoz deyil.
- **Sənaye və SCADA:** Temperatur, vibrasiya və cərəyanı birlikdə təhlil edib qeyri-adi davranışı aşkarlamaq. Kompüterin xəbərdarlığı nasazlığın sübutu deyil.
- **Səhiyyə:** Rentgen görüntüsündə diqqət tələb edən sahəni işarələmək. Yekun qiymətləndirməni həkim verir.
- **Mətn və maliyyə:** Spam ehtimalını və ya kart əməliyyatının riskini qiymətləndirmək. Bu proqnoz başqa bir sistemin qərarına giriş ola bilər.

Mətn, səs, görüntü və robotika bu üsulların pillələri deyil. Onlar **işin harada tətbiq olunduğunu** göstərir; maşın öyrənməsi və axtarış isə **işin necə görüldüyünü** göstərir.

## 3. AI-nin anlayış xəritəsi

- **Süni intellekt (Artificial Intelligence, AI):** Ən geniş sahə. Axtarışa əsaslanan üsulları (search-based methods), qayda və məntiqə əsaslanan yanaşmaları və öyrənən üsulları əhatə edə bilər.
- **Maşın öyrənməsi (Machine Learning, ML):** AI-nin nümunələrdən öyrənən qolu. Aşağıdakı bölgü dərsi anlamaq üçün sadələşdirilib; ML-nin bütün təsnifatları bu ikiliklə bitmir.
  - **Neyron olmayan modellər (non-neural models):** Qərar ağacı (decision tree), xətti reqressiya (linear regression), logistik reqressiya (logistic regression) və təsadüfi meşə (random forest).
  - **Neyron şəbəkələri (neural networks, NNs):** Azqatlı neyron şəbəkəsi (shallow neural network) və dərin neyron şəbəkəsi (deep neural network, DNN). **Dərin öyrənmə (Deep Learning, DL)** çoxlu emal qatından istifadə edən modellərlə öyrənmə yanaşmasıdır. GPT tipli dil modelləri buna nümunədir.

**Termin fərqi:** Çoxqatlı neyron şəbəkəsi (multilayer neural network) geniş ifadədir. Giriş və çıxış arasında bir gizli qatı (hidden layer) olan şəbəkə də çoxqatlı adlandırıla bilər, amma adətən azqatlı sayılır. «Çoxqatlı» ilə «dərin» tam sinonim deyil; hamının işlətdiyi sərt qat sayı sərhədi yoxdur.

![AI xəritəsi və qərar qəbul etmə](../diagrams/ders-01-ai-xeritesi.svg)

[AI xəritəsi: redaktə edilə bilən draw.io diaqramı](../diagrams/ders-01-ai-xeritesi.drawio)

## 4. Neyron olmayan modellər: eyni məntiq, fərqli çıxışlar

- **Xətti reqressiya (linear regression):** Köhnə evlərin sahəsi, otaq sayı və satış qiyməti verilir. Model əlaqəni öyrənib yeni ev üçün rəqəm, məsələn, 145 000 AZN təxmin edir. Bu rəqəm zəmanət və ya rəsmi qiymətləndirmə deyil.
- **Logistik reqressiya (logistic regression):** Məktub üçün spam ehtimalı verir. Məsələn, 0,80 bal çıxır; sistemin həddi 0,70-dirsə, məktub spam qovluğuna gedə bilər. Adına baxmayaraq, burada sinfi təyin etmək üçün istifadə olunur.
- **Qərar ağacı (decision tree):** Girişləri «göndərən tanışdırmı?», «məktubda şübhəli keçid varmı?» kimi budaqlanmalardan keçirib nəticəyə çatır. Sualları insan özü yazırsa, bu, əl ilə qurulmuş qərar ağacıdır; ML-də isə ağacın bölmələri verilənlərdən öyrənilə bilər.
- **Təsadüfi meşə (random forest):** Bir ağac yox, bir neçə qərar ağacı nəticə verir. Məsələn, ağacların əksəriyyəti məktubu spam sayırsa, yekun təsnifat spam ola bilər.

## 5. Azqatlı və dərin şəbəkə: eyni pişik şəklinə baxaq

**Tapşırıq:** Şəkildə pişik var, ya yoxdur? Şəkil girişdir, «pişik var» ehtimalı isə çıxışdır. Bu, **təsnifatdır (classification)**.

- **Azqatlı şəbəkə (shallow neural network):** Sadə və bənzər fonlu şəkillərdə siluet və ya kənarların müəyyən düzülüşü kifayət edə bilər. Siluet yalnız izah üçün nümunədir; azqatlı şəbəkə yalnız siluet görmür.
- **Dərin şəbəkə (deep neural network):** Məsələn, bir görüntü şəbəkəsinin erkən qatları kənar və tekstura kimi sadə naxışlara, sonrakı qatları isə onların daha mürəkkəb birləşmələrinə reaksiya verə bilər. Qismən örtülü pişikdə bütöv siluet görünməsə də, qulaqvari və quyruqvari siqnallar birlikdə proqnoza kömək edə bilər. Şəbəkə şüurlu şəkildə «əvvəl qulağı tapım, sonra quyruğu axtarım» demir və görünməyən ayaqların sayını mütləq çıxarmır.
- **Bir pişik və beş pişik:** Qat sayı neçə pişik tapılacağını müəyyən etmir. «Şəkildə pişik varmı?» başqa, «hər pişiyin yeri haradır?» başqa tapşırıqdır. İkincisi **obyekt aşkarlamadır (object detection)**. Tapılan obyektləri saymaq isə sayma (counting) addımıdır. Nəticəyə görüntünün fonu, işığı, örtülmə və təlim məlumatının müxtəlifliyi də təsir edir.
- **Başqa sadə misal:** Əlyazma rəqəminin şəklindən «7» sinfini seçmək də təsnifatdır. Sadə görüntülər üçün azqatlı şəbəkə işləyə bilər; daha dəyişkən hallarda dərin şəbəkə faydalı ola bilər. Daha dərin olmaq təkbaşına daha yaxşı nəticə demək deyil.

## 6. Qərar qəbul etmə (decision making)

**Qərar qəbul etmə (decision making)** mümkün addımlardan birini seçmək prosesidir. Bu, ayrıca bir ML modeli deyil. **Qərar ağacı (decision tree)** isə təsnifat, proqnoz və ya seçim üçün istifadə oluna bilən konkret quruluşdur.

1. **Giriş (input):** Kart əməliyyatının məbləği, şəhəri və digər göstəricilər.
2. **Proqnoz (prediction):** Model əməliyyat üçün, məsələn, 0,82 risk balı verir. Bu rəqəm uydurma dərs nümunəsidir, saxtakarlığın sübutu deyil.
3. **Qərar qaydası (decision rule):** Nümunə üçün, risk 0,75-dən yüksəkdirsə, əməliyyatı əlavə yoxlamaya göndər.
4. **Addım (action):** Burax, əlavə doğrulama istə və ya insanın yoxlamasına ötür. Modelin balı ilə görülən əməliyyat eyni şey deyil.

Eyni qərarı insan, yazılı qayda, axtarış üsulu və ya modeldən istifadə edən sistem verə bilər. Həddi dəyişsən, model eyni qalsa da, yanlış siqnalların sayı və həqiqi halları qaçırmaq riski dəyişə bilər. Şahmatda seçilən addım gedişdir; SCADA-da isə operatora xəbərdarlıq göndərmək ola bilər.

## 7. Yoxlama və cavab açarı

1. Saat 19:00-da yanan işıq nədir? **Hazır qayda ilə avtomatlaşdırma.**
2. Oyundan nümunə öyrənmədən bir neçə mümkün gedişə baxan proqram nə edir? **Axtarışa əsaslanan seçim.**
3. Evin qiymətini nümunələrdən öyrənən xətti model neyron şəbəkəsidirmi? **Xeyr, amma maşın öyrənməsi ola bilər.**
4. Şəkildə pişiyin olub-olmadığını yoxlamaq və beş pişiyin yerini tapmaq eynidirmi? **Xeyr: birincisi təsnifat, ikincisi obyekt aşkarlamadır.**
5. Kart modelinin çıxışı 0,82-dir. Bu, əməliyyatın rədd edildiyi deməkdirmi? **Xeyr. Nə ediləcəyini ayrıca qərar qaydası və ya səlahiyyətli şəxs müəyyən edir.**
6. Bir gizli qatı olan şəbəkəni «çoxqatlı» adlandırmaq onun dərin olduğunu göstərirmi? **Xeyr. Bir gizli qatlı şəbəkə adətən azqatlı sayılır.**

**Yekun:** AI geniş sahədir. ML nümunələrdən öyrənən qoldur. Neyron şəbəkələri ML model ailələrindən biridir; dərin öyrənmə onun çoxqatlı yanaşmalarından istifadə edir. Proqnoz nə gözlədiyimizi, qərar isə nə edəcəyimizi söyləyir.

**Növbəti dərs:** AI sahələrinin xəritəsini daha geniş təsnif edəcəyik. Modelin quruluşu və təlim prosesi sonrakı dərslərdə ayrıca açılacaq.
