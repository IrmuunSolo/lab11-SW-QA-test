# Лаборатори №11 — Mutation testing — PIT-ээр тестийн чанараа хэмжих

- Хичээл: F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест
- Оюутан: Л. Ирмүүн
- Оюутны код: B232270021
- Үйлдлийн систем: Ubuntu Linux
- IDE: Visual Studio Code

## Ажлын орчин

```text
=== java -version ===
openjdk version "21.0.12.1" 2026-08-18
OpenJDK Runtime Environment (build 21.0.12.1+1-1-24.04.4-Ubuntu)
OpenJDK 64-Bit Server VM (build 21.0.12.1+1-1-24.04.4-Ubuntu, mixed mode, sharing)

=== mvn -version ===
Apache Maven 3.8.7
Maven home: /usr/share/maven
Java version: 21.0.12.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-21-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "7.0.0-42-generic", arch: "amd64", family: "unix"

=== locale charmap ===
UTF-8
```

Java 21 орчинд Java 17-д зориулж хөрвүүлэхийн тулд `pom.xml`-д
`maven-compiler-plugin` 3.13.0 хувилбарыг тодорхой заасан.

## Эхний хэмжилт

Starter-ийн тестүүдээр `mvn clean verify` болон PIT ажиллуулав.

| Хэмжүүр | Үр дүн |
|---|---:|
| JaCoCo Line Coverage | 25/25 (100%) |
| JaCoCo Branch Coverage | 38/41 (92.68%) |
| PIT Mutation Coverage | 17/63 (27%) |
| PIT Test Strength | 27% |
| Хамралтгүй мутант | 0 |

![Starter тестүүдийн JaCoCo тайлан](results/jacoco-start.png)

JaCoCo-ийн Line Coverage 100% байгаа нь тестүүд бүх мөрийг
ажиллуулсныг харуулж байна. Гэсэн ч PIT-ийн 63 мутантаас
17-г л илрүүлсэн нь кодоор дамжих болон үр дүнг хангалттай
нарийн шалгах хоёр өөр зүйл болохыг харууллаа. Дараагийн шатанд
`SURVIVED` мутант бүрийг шинжилж, ямар assertion эсвэл оролт
дутсаныг тогтооно.

Нотолгоо

- [Maven verify гаралт](results/mvn-verify-start.txt)
- [JaCoCo CSV](results/jacoco-start.csv)
- [PIT-ийн бүтэн гаралт](results/pit-start.txt)

## A. Амьд үлдсэн мутантуудын ангилал

| Метод, мөр | `SURVIVED` мутаци | Тоо | Ангилал | Үндэслэл ба хийх шалгалт |
|---|---|---:|---|---|
| `letterGrade`, 20 | `changed conditional boundary` ×2 | 2 | Тест дутуу | Оролтын хязгаарыг өөрчлөхөд `0` эсвэл `100` дээр зан төлөв ялгарна. `0 → F`, `100 → A` гэж шалгана. |
| `letterGrade`, 23 | `changed conditional boundary`, comparison check → `true` / `false`, return → `""` | 4 | Тест дутуу | А дүнгийн нөхцөл эсвэл буцаах утга өөрчлөгдвөл үр дүн ялгарна. `90 → A`, `89.99 → B` гэж шалгана. |
| `letterGrade`, 24 | `changed conditional boundary`, comparison check → `true` / `false`, return → `""` | 4 | Тест дутуу | B дүнгийн нөхцөл эсвэл буцаах утга өөрчлөгдвөл үр дүн ялгарна. `80 → B`, `79.99 → C` гэж шалгана. |
| `letterGrade`, 25 | `changed conditional boundary`, comparison check → `true` / `false`, return → `""` | 4 | Тест дутуу | C дүнгийн нөхцөл эсвэл буцаах утга өөрчлөгдвөл үр дүн ялгарна. `70 → C`, `69.99 → D` гэж шалгана. |
| `letterGrade`, 26 | `changed conditional boundary`, comparison check → `true` / `false`, return → `""` | 4 | Тест дутуу | D дүнгийн нөхцөл эсвэл буцаах утга өөрчлөгдвөл үр дүн ялгарна. `60 → D`, `59.99 → F` гэж шалгана. |
| `letterGrade`, 27 | return → `""` | 1 | Тест дутуу | Хоосон мөр нь `F`-ээс ялгаатай ч `assertNotNull`-ийг давна. `F` утгыг яг шалгана. |
| `gpa`, 36 | `Changed switch default to be first case` | 1 | Тест дутуу | `F` дүн default салаагаар 0 оноо өгөх ёстой. Зөвхөн `F` дүнтэй массивын голч `0.0` гэдгийг шалгана. |
| `gpa`, 38 | `Replaced double addition with subtraction` | 1 | Тест дутуу | B дүн голчид `+3` нэмэх ёстой. Зөвхөн B дүнтэй массивын голчийг `3.0` гэж шалгана. |
| `gpa`, 40 | `Replaced double addition with subtraction` | 1 | Тест дутуу | D дүн голчид `+1` нэмэх ёстой. Зөвхөн D дүнтэй массивын голчийг `1.0` гэж шалгана. |
| `gpa`, 44 | return → `0.0d` | 1 | Тест дутуу | Тэгээс их хүлээгдэж буй голчийг `0.0`-оос ялгахын тулд тооцоолсон голчийг яг шалгана. |
| `scholarship`, 48 | `changed conditional boundary` ×2, comparison check → `true` ×1 | 3 | Тест дутуу | Оролтын шалгалт өөрчлөгдвөл зөв буюу буруу оролтыг хүлээж авах эсэх ялгарна. GPA `0`, `4`, кредит `0` болон буруу оролтуудыг тусад нь шалгана. |
| `scholarship`, 51 | equality check → `true` / `false` | 2 | Тест дутуу | Зөрчилтэй үед 0%, ижил GPA ба кредиттэй зөрчилгүй үед эерэг хувь гарах ёстой. Хоёр оролтын үр дүнг яг шалгана. |
| `scholarship`, 52 | `changed conditional boundary` ×2, comparison check → `true` ×2 / `false` ×2, return → `0` | 7 | Тест дутуу | GPA `3.8`, кредит `15` дээр 100% гарах ёстой. GPA эсвэл кредитийг дангаар нь босгоос доогуур болгож, доод шатны хувийг яг шалгана. |
| `scholarship`, 53 | `changed conditional boundary` ×2, comparison check → `true` ×2 / `false` ×2, return → `0` | 7 | Тест дутуу | GPA `3.4`, кредит `12` дээр 70% гарах ёстой. GPA эсвэл кредитийг дангаар нь босгоос доогуур болгож, доод шатны хувийг яг шалгана. |
| `scholarship`, 54 | `changed conditional boundary`, comparison check → `true` / `false`, return → `0` | 4 | Тест дутуу | GPA `3.0` дээр 50%, түүнээс доош 0% гарах ёстой. Хоёр талын үр дүнг яг шалгана. |
| **Нийт** | | **46** | | |

## B1. Assertion чангалах

Starter-ийн 6 тестийн оролтыг хэвээр ашиглаж, үр дүнгийн
шалгалтыг нарийвчилсан. `letterGrade()` нь A–F үсгэн дүнг,
`gpa()` нь 3.5, 1.5, 0.0 гэсэн голчийг, `scholarship()` нь
100, 70, 50, 0, 0 гэсэн хувийг тус тус буцаахыг `assertEquals`-ээр
шалгасан. Буруу оролтыг шалгадаг `assertThrows` тестүүдийг хэвээр үлдээсэн.

| Хэмжилт | Үүссэн мутант | Илрүүлсэн мутант | Mutation Coverage | Test Strength |
|---|---:|---:|---:|---:|
| Эхний хэмжилт | 63 | 17 | 27% | 27% |
| B1 — Assertion чангалсны дараа | 71 | 49 | 69% | 69% |

PIT-ийн тайлагнасан Mutation Coverage 27%-аас 69% болж,
42 нэгж хувиар өссөн. Жишээлбэл, өмнөх `assertNotNull` нь
хоосон мөрийг зөвшөөрдөг байсан бол `assertEquals("A", ...)`
нь хоосон мөр болон буруу үсгэн дүнг хоёуланг нь илрүүлнэ.
Хоёр хэмжилтийн нийт мутантын тоо 63 ба 71 гэж ялгаатай гарсан
тул хүснэгтэд ажиллуулалт бүрийн бодит тоог тусгасан.
B1 хэмжилтэд хамралтгүй мутант 0 байсан.

- [B1 үеийн PIT лог](results/pit-B1.txt)

## B2. Зааг утгын тестүүд

B1-ийн 6 тест дээр 5 тест нэмсэн. Дүнгийн ангиллын зааг бүрд
босгон дээрх болон доорх утгыг шалгаж, 0 ба 100 оноог хамруулсан.
GPA-ийн A, B, C, D, F дүн бүрийн оноог тусад нь шалгасан.
Тэтгэлгийн 100%, 70%, 50%-ийн босго, GPA ба кредитийн оролтын
хязгаар, сахилгын зөрчлийн нөхцөлийг мөн шалгасан.

| Үе шат | Үүссэн мутант | Илрүүлсэн мутант | Mutation Coverage | Test Strength |
|---|---:|---:|---:|---:|
| Эхний хэмжилт | 63 | 17 | 27% | 27% |
| B1 — Assertion чангалах | 71 | 49 | 69% | 69% |
| B2 — Зааг утгын тест нэмэх | 63 | 63 | 100% | 100% |

B2-д нийт 11 тест ажиллаж, Failures, Errors, Skipped бүгд 0 байв.
PIT-ийн энэ ажиллуулалтаар үүссэн 63 мутант бүгд илэрч,
хамралтгүй мутант 0 байв. Хүснэгтэд ажиллуулалт бүрийн логт
бүртгэгдсэн нийт мутантын тоог ашигласан.

- [B2 үеийн PIT лог](results/pit-B2.txt)

![B2 үеийн PIT тайлан](results/pit-B2.png)

## C. Гар мутацийн туршилт

`scholarship()`-ийн 100%-ийн тэтгэлгийн нөхцөл дэх `gpa >= 3.8`-ийг
түр `gpa > 3.8` болгож, `mvn -B -Dstyle.color=never test` ажиллуулав.
`scholarship(3.8, 15, false)` дуудлага 100%-ийн нөхцөлийг алгасаж,
70%-ийн дүрэмд шилжсэн. Нийт 11 тестээс 2 нь унаж, Errors болон
Skipped тус бүр 0 байв. Maven `BUILD FAILURE` гэж мэдээлсэн.

```text
ScholarshipCalculatorTest.scholarship_checksInputLimitsAndViolation:123 expected: <100> but was: <70>
ScholarshipCalculatorTest.scholarship_returns100AtBothThresholds:100 expected: <100> but was: <70>
```

- [Гар мутацийн JUnit лог](results/mvn-test-manual-mutant.txt)

### Equivalent мутантын жишээ

`credits < 0` нөхцөлийг `credits <= -1` болгож солих нь equivalent
мутацийн жишээ юм. `credits` нь `int` тул хоёр нөхцөл ижил оролтуудад
үнэн болж, функцийн буцаах утга болон exception ижил байна.

## Дүгнэлт

Эхний тестүүд кодын 25 мөрийг бүгдийг ажиллуулсан ч PIT-ийн 63 мутантаас
17-г илрүүлсэн. JaCoCo нь кодын ямар хэсэг ажилласныг хэмждэг бол PIT нь
кодод зориуд оруулсан өөрчлөлтийг тестүүд илрүүлж байгаа эсэхийг шалгадаг.
Assertion-уудыг яг утга шалгадаг болгосны дараа PIT 69% гэж тайлагнасан.
Зааг утгын тестүүдийг нэмсний дараах ажиллуулалтад үүссэн 63 мутант бүгд
илэрсэн. GPA-ийн 3.8 босгыг гар аргаар өөрчлөхөд хоёр тест 100 ба 70
гэсэн үр дүнгийн ялгааг илрүүлсэн. Equivalent мутантыг ангилахад тухайн
өөрчлөлт бүх боломжит оролтод ижил зан төлөвтэй эсэхийг үндэслэх шаардлагатай.

## AI туслах ашигласан байдал

ChatGPT-ийг PIT тайлан дахь амьд мутантуудыг ангилах, assertion болон зааг
утгын тест бичихэд туслах, README-г нэгтгэхэд ашигласан.
Maven, JaCoCo болон PIT-ийг өөрийн Ubuntu орчинд ажиллуулж, тайланд бодит
логийн үр дүнг оруулсан.
