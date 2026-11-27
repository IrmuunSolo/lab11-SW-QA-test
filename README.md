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