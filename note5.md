# UK E-Commerce Verilənləri üzrə Gəlir Analizi və Müştəri Səviyyəsində Aqreqasiya

## 1. Verilənlərə Ümumi Baxış

- **Dataset:** `data.csv` 
- **Ölçü:** 541,909 sətir, 8 sütun
- **İstifadə olunan kitabxanalar:** pandas, matplotlib, seaborn
- **Məqsəd:** tranzaksiya verilənlərini təmizləmək, Revenue metrikasını yaratmaq, müştəri, ölkə və məhsul səviyyəsində aqreqasiya aparmaq.

## 2. Verilənlərin Yoxlanılması

- Data `pd.read_csv(..., encoding='ISO-8859-1')` ilə yükləndi.
- `shape`, `head()`, verilən tipləri (`dtypes`) və boş dəyərlər (`isnull().sum()`) yoxlanıldı.
- `InvoiceDate` sütunu datetime tipinə çevrildi.

## 3. Verilənlərin Təmizlənməsi

- **Boş CustomerID:** 135,080 sətirdə CustomerID boşdur. Bu sətirlər müştəri səviyyəsində analizdən kənarda saxlanıldı.
- **Ləğv edilmiş sifarişlər:** `InvoiceNo` "C" hərfi ilə başlayan sətirlər ayrıca `cancelled_orders` DataFrame-ində toplandı.
- **Mənfi Quantity:** `Quantity` dəyəri mənfi olan sətirlər  ayrıca `negative_quantity` DataFrame-ində toplandı və ayrıca analiz edildi.
- Əsas (təmiz) DataFrame-dən bu şərtləri ödəyən sətirlər çıxarıldı. Ləğv edilmiş və mənfi sətirlər yalnız return rate analizi üçün saxlanıldı.
- **Təmizləmədən sonra qalan sətir sayı:** 397,924 (541,909 sətirdən 143,985 sətir çıxarıldı).

## 4. Yeni Sütunlar və Aqreqasiyalar

- **Revenue:** `Revenue = Quantity * UnitPrice`
- **Müştəri səviyyəsi:** `CustomerID` üzrə qruplaşdırma aparıldı, ümumi gəlir və unikal sifariş sayı (unikal InvoiceNo) hesablandı. **Orta sifariş dəyəri (Average Order Value)** = ümumi gəlir / sifariş sayı. Bütün müştərilər üzrə orta sifariş dəyəri 392£-dir. Gəlirə görə ilk 5 müştəri müəyyən edildi. Ən yüksək gəlirli müştəri 14646 nömrəlidir: 74 unikal sifariş, 280,206.02£ ümumi gəlir, 3,786.56£ orta sifariş dəyəri.
- **Ölkə səviyyəsi:** hər ölkə üzrə ümumi gəlir və sifariş sayı hesablandı, hər ölkənin ümumi gəlirdəki **faiz payı** tapıldı. Gəlirə görə ilk 10 ölkə çıxarıldı. United Kingdom ümumi gəlirin 82%-ni,Netherlands 3.2%, EIRE 2.9%, Germany 2.5%-i təşkil edir.
- **Aylıq trend:** `InvoiceDate`-dən `Month` sütunu çıxarıldı, gəlir aylar üzrə qruplaşdırıldı və ən yüksək 5 ay müəyyən edildi (5, 9, 10, 11 və 12-ci aylar). Ən yüksək gəlir noyabr ayındadır: 1,161,817£ (təxminən 1.16M£). Ardınca dekabr (1,090,906£) və oktyabr (1,039,318£) gəlir.
- **Məhsul səviyyəsi:** satılan ümumi miqdara (Quantity) görə ilk 20 məhsul çıxarıldı. İlk üçlük: PAPER CRAFT, LITTLE BIRDIE (80,995 ədəd), MEDIUM CERAMIC TOP STORAGE JAR (77,916 ədəd), WORLD WAR 2 GLIDERS ASSTD DESIGNS (54,415 ədəd).
- **Return rate:** hər ölkə üzrə ləğv edilmiş sifarişlərin ümumi sifarişlərə nisbəti (%) hesablandı. Ən yüksək nisbətlər: Czech Republic (60%), Malta və Saudi Arabia (hər biri 50%), Japan (32%). Bu ölkələrdə sifariş sayı azdır, ona görə nəticə ehtiyatla qiymətləndirilməlidir.

## 5. Bonus Hissələr

- Gəlirə görə **ilk 10 müştəri** müəyyən edildi və onların **aylıq xərcləmə trendi** göstərildi.
- **Basket size:** hər invoice üzrə unikal məhsul (StockCode) sayı hesablandı, sonra ölkələr üzrə orta göstərici tapıldı.

## 6. Vizuallaşdırmalar

1. Aylar üzrə gəlir: line chart
2. Gəlirə görə ilk 10 ölkə: bar chart
3. Ən çox satılan 20 məhsul (miqdara görə): horizontal bar chart
4. Ölkələr üzrə ləğv (return) nisbəti: horizontal bar chart

## 7. Business Insights

Insight 1: Gəlirin bir bazarda cəmləşməsi (Country Concentration Risk)

Rəqəmlər: United Kingdom ümumi gəlirin 82%-ni verir. Netherlands 3.2%, EIRE 2.9%, Germany 2.5%. Bu üç ixrac bazarı birlikdə 8.6% təşkil edir.

İxrac gəlirinin (18%) təxminən yarısı bu üç ölkədən gəlir, qalanı onlarla kiçik bazara səpələnib. Yəni biznes praktiki olaraq tək bazardan asılıdır.

UK payını tədricən azaltmaq üçün Netherlands, EIRE və Germany bazarlarına fokuslanmaq (ayrıca kampaniya) kiçik ölkələrə isə ayrıca resurs xərcləməmək.

Insight 2: Gəlirin ilin son aylarında cəmləşməsi (Seasonality)

Rəqəmlər: Ən yüksək gəlir noyabrdadır (1,161,817£), ardınca dekabr (1,090,906£) və oktyabr (1,039,318£). Bu üç ay birlikdə təxminən 3.29M£ edir.

Gəlirin böyük hissəsi oktyabr-dekabr dövründə formalaşır. Bu, Milad öncəsi alışlarla əlaqəli ola bilər. Buna görə stok və kampaniya planı sentyabrdan hazırlanmalı, zəif aylarda isə tələbi artırmaq üçün ayrıca təkliflər düşünülməlidir.

Insight 3: Tələbin bir neçə məhsulda cəmləşməsi (Top Products)

Quantity üzrə ən çox satılan məhsullar: PAPER CRAFT, LITTLE BIRDIE (80,995 ədəd), MEDIUM CERAMIC TOP STORAGE JAR (77,916 ədəd) və WORLD WAR 2 GLIDERS ASSTD DESIGNS (54,415 ədəd).

Satış bir neçə məhsulda cəmləşir, ona görə bu məhsulların stoku daim təmin olunmalıdır, çatışmazlıq gəlir itkisi yaradar.

Insight 4: Ölkələr üzrə yüksək ləğv (return) nisbəti

Ləğv edilmiş sifarişlərin payı ən yüksək olan ölkələr: Czech Republic (60%), Malta və Saudi Arabia (hər biri 50%), Japan (32%).

Bu ölkələrdə sifarişlərin üçdə birindən yarısına qədəri ləğv olunur, bu isə ortalama göstəricidən xeyli yüksəkdir. Bunlar "high-return market" kimi işarələnməlidir. Səbəb (məhsul, çatdırılma, təsvir) verilənlərdən görünmür, ona görə əvvəlcə bu bazarlarda problemin harada olduğunu yoxlamaq lazımdır. Bu ölkələrə marketinq xərcini artırmazdan əvvəl ləğv nisbətini azaltmaq daha səmərəlidir.

Insight 5: Müştəri səviyyəsində gəlirin paylanması (Customer Concentration)

Ən yüksək gəlirli müştəri 14646 nömrəlidir: 74 unikal sifariş, 280,206.02£ ümumi gəlir, 3,786.56£ orta sifariş dəyəri. Bu, ümumi ortalamadan (392£) təxminən 10 dəfə yüksəkdir.

Yüksək sifariş dəyəri və tez-tez alış bu müştərinin topdan alıcı olduğunu göstərir. Top 5-in payı aşağı olduğundan gəlir bir neçə müştəriyə bağlı deyil, risk azdır.

8.Conclusion
