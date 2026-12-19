# Лаб 16 — Тест дизайны хүснэгт (Хэсэг 1)

Оюутан: Л.Мөнхжин (B242270094) · F.CSA313

Спецификаци — `TicketPricing.java`-гийн Javadoc. Хүлээгдэх үр дүн бүрийг зөвхөн
спецификацаас тооцсон, кодын одоогийн зан төлөвөөс БИШ.

> **AI тусламжийн тэмдэглэл (ил тод байдал):** Энэ баримтын жишиг хувилбарыг
> AI туслах (Claude Code) Javadoc спецификацаас бэлтгэсэн. Хүлээгдэх утга бүрийг
> спецификацийн дүрмийг бие даан хэрэгжүүлсэн жижиг загвараар дахин тооцож
> тулгасан (кодыг ашиглаагүй). Codex хүснэгтийн утгыг Javadoc-тай тулгаж шалгасан.

## 1. Equivalence partitioning — ангиуд

### basePrice(age)

| № | Анги | Муж | Хүлээгдэх үр дүн |
|---|------|-----|------------------|
| E1 | Хүчингүй доод | age < 0 | IllegalArgumentException |
| E2 | Багачууд | 0 <= age <= 5 | 0 |
| E3 | Хүүхэд | 6 <= age <= 17 | 5000 |
| E4 | Том хүн | 18 <= age <= 64 | 10000 |
| E5 | Ахмад | 65 <= age <= 120 | 4000 |
| E6 | Хүчингүй дээд | age > 120 | IllegalArgumentException |

Ангиуд давхцалгүй, цоорхойгүй: бүх бүхэл тоон `age` яг нэг ангид орно.

### finalPrice(age, weekend, groupSize) — нэмэлт хэмжигдэхүүнүүд

| № | Анги | Муж/утга | Хүлээгдэх нөлөө |
|---|------|----------|-----------------|
| F1 | Амралтын бус өдөр | weekend = false | Нэмэгдэлгүй: үнэ = суурь үнэ |
| F2 | Амралтын өдөр | weekend = true | Суурь үнэ дээр 20% нэмэгдэл: суурь × 120 / 100 |
| F3 | Хүчингүй бүлэг | groupSize < 1 | IllegalArgumentException |
| F4 | Жижиг бүлэг | 1 <= groupSize <= 9 | Хөнгөлөлтгүй |
| F5 | Том бүлэг | groupSize >= 10 | Нэмэгдлийн ДАРААХ үнээс 15% хөнгөлөлт: үнэ × 85 / 100 |
| F6 | Хүчингүй нас (finalPrice-аар) | age < 0 эсвэл age > 120 | basePrice-аас IllegalArgumentException |

Тооцооны дараалал (спецификацаас): `суурь → (weekend бол +20%) → (groupSize >= 10 бол −15%)`.
Бүх тооцоо `int`. Энэ төслийн суурь үнэ (0, 4000, 5000, 10000) дээр 20% ба 15% нь
бүхэл гарах тул бутархай таслах асуудал үүсэхгүй.

### Гараар тооцсон эцсийн үнийн матриц

| Суурь (анги) | F1+F4 | F2+F4 | F1+F5 | F2+F5 |
|---|---|---|---|---|
| 0 (E2) | 0 | 0 | 0 | 0 |
| 5000 (E3) | 5000 | 6000 | 4250 | 5100 |
| 10000 (E4) | 10000 | 12000 | 8500 | 10200 |
| 4000 (E5) | 4000 | 4800 | 3400 | 4080 |

Жишээ: том хүн, амралтын өдөр, 10 хүн → 10000 + 20% = 12000 → 12000 − 15% = **10200**.
Үржүүлэх үйлдэл байр сэлгэх чанартай тул дараалал зөвхөн `int` таслалтаар л нөлөөлнө;
энэ төслийн утгууд дээр таслалт гарахгүй. Иймд T19–T24 нь хоёр дүрмийн хэмжээг
(20% ба 15%) хамтад нь шалгана.

## 2. Boundary value analysis — зааг утгууд

| Зааг | Тестлэх утгууд | Яагаад |
|------|----------------|--------|
| E1 / E2 | -1, 0 | Хүчингүй/багачуудын зааг |
| E2 / E3 | 5, 6 | Багачууд (0) → хүүхэд (5000) |
| E3 / E4 | 17, 18 | Хүүхэд (5000) → том хүн (10000) |
| E4 / E5 | 64, 65 | Том хүн (10000) → ахмад (4000) |
| E5 / E6 | 120, 121 | Ахмад (4000) → хүчингүй дээд |
| F3 / F4 | 0, 1 | Хүчингүй бүлэг → хамгийн жижиг хүчинтэй бүлэг |
| F4 / F5 | 9, 10 | Хөнгөлөлтгүй → 15% хөнгөлөлттэй |
| F1 / F2 | false, true | Нэмэгдлийн хэмжээ яг 20% эсэх (зөвхөн чиглэл биш) |

## 3. Тестийн төлөвлөгөө

Мөр бүр нэг JUnit тест эсвэл `@ParameterizedTest` + `@CsvSource`-ийн нэг мөр болно.
Санал болгох тестийн нэр (camelCase, Checkstyle-д нийцнэ) «JUnit» баганад.

| ID | Дуудлага | Хүлээгдэх үр дүн | EP/BVA эх | JUnit |
|----|----------|------------------|-----------|-------|
| T1 | basePrice(-1) | IllegalArgumentException | E1, зааг E1/E2 | invalidAgeThrows |
| T2 | basePrice(121) | IllegalArgumentException | E6, зааг E5/E6 | invalidAgeThrows |
| T3 | basePrice(0) | 0 | E2, зааг E1/E2 | basePriceAtBoundaries |
| T4 | basePrice(5) | 0 | E2, зааг E2/E3 | basePriceAtBoundaries |
| T5 | basePrice(6) | 5000 | E3, зааг E2/E3 | basePriceAtBoundaries |
| T6 | basePrice(17) | 5000 | E3, зааг E3/E4 | basePriceAtBoundaries |
| T7 | basePrice(18) | 10000 | E4, зааг E3/E4 | basePriceAtBoundaries |
| T8 | basePrice(64) | 10000 | E4, зааг E4/E5 | basePriceAtBoundaries |
| T9 | basePrice(65) | 4000 | E5, зааг E4/E5 | basePriceAtBoundaries |
| T10 | basePrice(120) | 4000 | E5, зааг E5/E6 | basePriceAtBoundaries |
| T11 | finalPrice(30, false, 1) | 10000 | E4 + F1 + F4, зааг F3/F4 | finalPriceCombinations |
| T12 | finalPrice(30, true, 1) | 12000 | E4 + F2 + F4 | finalPriceCombinations |
| T13 | finalPrice(12, true, 1) | 6000 | E3 + F2 + F4 | finalPriceCombinations |
| T14 | finalPrice(70, true, 1) | 4800 | E5 + F2 + F4 | finalPriceCombinations |
| T15 | finalPrice(3, true, 1) | 0 | E2 + F2 + F4 | finalPriceCombinations |
| T16 | finalPrice(30, false, 9) | 10000 | E4 + F1 + F4, зааг F4/F5 | finalPriceCombinations |
| T17 | finalPrice(30, false, 10) | 8500 | E4 + F1 + F5, зааг F4/F5 | finalPriceCombinations |
| T18 | finalPrice(30, true, 9) | 12000 | E4 + F2 + F4, зааг F4/F5 | finalPriceCombinations |
| T19 | finalPrice(30, true, 10) | 10200 | E4 + F2 + F5 (дараалал) | finalPriceCombinations |
| T20 | finalPrice(12, true, 10) | 5100 | E3 + F2 + F5 | finalPriceCombinations |
| T21 | finalPrice(70, true, 10) | 4080 | E5 + F2 + F5 | finalPriceCombinations |
| T22 | finalPrice(70, false, 10) | 3400 | E5 + F1 + F5 | finalPriceCombinations |
| T23 | finalPrice(65, true, 1) | 4800 | E5 зааг + F2 | finalPriceCombinations |
| T24 | finalPrice(6, true, 10) | 5100 | E3 зааг + F2 + F5 | finalPriceCombinations |
| T25 | finalPrice(30, false, 0) | IllegalArgumentException | F3, зааг F3/F4 | invalidGroupThrows |
| T26 | finalPrice(30, true, -1) | IllegalArgumentException | F3 | invalidGroupThrows |
| T27 | finalPrice(-1, false, 1) | IllegalArgumentException | F6 (E1) | invalidAgeInFinalPriceThrows |
| T28 | finalPrice(121, false, 1) | IllegalArgumentException | F6 (E6) | invalidAgeInFinalPriceThrows |

Хамрах хүрээ: `basePrice`-ийн 6 EP анги бүгд, 5 насны зааг бүрийн хоёр тал;
`weekend`-ийн хоёр утга дөрвөн хүчинтэй насны ангитай; `groupSize`-ийн 0/1 ба 9/10
заагууд; нэмэгдэл ба хөнгөлөлтийн хамтарсан тохиолдол (T19–T24); `finalPrice`-аар
хүчингүй нас дамжих тохиолдол (T27–T28).

Эхлэлийн 8 тестийг (toddlerFree, childPrice, adultPrice, seniorPrice,
negativeAgeThrows, zeroGroupThrows, weekendCostsMore, groupDiscountWeekday)
регресс болгон хэвээр үлдээнэ.
