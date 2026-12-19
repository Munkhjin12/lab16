# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

**Оюутан:** Л.Мөнхжин · **Код:** B242270094 · **Хичээл:** F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест (2026)

Кино театрын тасалбарын үнийн логик (`TicketPricing`): Javadoc спецификациас тест дизайн →
JUnit 5 тестүүд → нуугдсан алдааг илрүүлж засах → хамралтын хаалга → PIT mutation testing.

> **AI тусламжийн тэмдэглэл.** Энэ төслийн техникийн ажлын жишиг хувилбар (тест дизайн,
> JUnit тестүүд, алдааны шинжилгээ, засвар, PIT шинжилгээ болон энэ тайлан, түүний дотор
> дүгнэлт) Claude Code (AI туслах)-ийн тусламжтайгаар бэлтгэгдсэн; Git/GitHub урсгалыг
> (commit, PR, CI) Codex гүйцэтгэсэн. Тайлан дахь бүх тоо `results/` доторх бодит
> ажиллуулалтын гаралтаас авсан.

## Орчны хувилбар

[`results/versions.txt`](results/versions.txt)-ийн бүрэн гаралт:

```text
openjdk version "17.0.18" 2026-01-20
OpenJDK Runtime Environment Homebrew (build 17.0.18+0)
OpenJDK 64-Bit Server VM Homebrew (build 17.0.18+0, mixed mode, sharing)
Apache Maven 3.9.12 (848fbb4bf2d427b72bdb2471c22fced7ebd9a7a1)
Maven home: /opt/homebrew/Cellar/maven/3.9.12/libexec
Java version: 17.0.18, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk@17/17.0.18/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8
OS name: "mac os x", version: "27.2.1", arch: "aarch64", family: "mac"
```

CI: GitHub Actions, Temurin JDK 17, `mvn -B verify` (Checkstyle → тест → JaCoCo хамралт ≥ 80%).

## 1. Тест дизайн (EP + BVA)

Бүрэн хүснэгт: [`test-design.md`](test-design.md) — тестээс өмнө тусдаа commit-оор орсон.

- **EP, `basePrice(age)`** — 6 анги: E1 `age < 0` (exception), E2 0–5 (0), E3 6–17 (5000),
  E4 18–64 (10000), E5 65–120 (4000), E6 `age > 120` (exception).
- **EP, `finalPrice`** — F1/F2 weekend худал/үнэн (+20%), F3 `groupSize < 1` (exception),
  F4 1–9 (хөнгөлөлтгүй), F5 `>= 10` (нэмэгдлийн дараах үнээс −15%), F6 хүчингүй нас.
- **BVA** — нас: −1/0, 5/6, 17/18, 64/65, 120/121; groupSize: 0/1, 9/10; weekend: false/true.
- **Тестийн төлөвлөгөө** — T1–T28, JUnit 5 `@ParameterizedTest`-ээр хэрэгжсэн:

| JUnit тест | Эх сурвалж | Тохиолдол | Parameter source |
|---|---|---|---|
| `invalidAgeThrows` | T1–T2 | 2 | `@ValueSource` |
| `basePriceAtBoundaries` | T3–T10 | 8 | `@CsvSource` |
| `finalPriceCombinations` | T11–T24 | 14 | `@CsvSource` |
| `invalidGroupThrows` | T25–T26 | 2 | `@CsvSource` |
| `invalidAgeInFinalPriceThrows` | T27–T28 | 2 | `@ValueSource` |

Starter-ийн 8 тест регресс болгон хэвээр үлдсэн: нийт **36 тест**.

## 2. Эхлэлийн хэмжилт (starter, засвараас өмнө)

| Хэмжүүр | Үр дүн | Эх файл |
|---|---|---|
| Тест | `Tests run: 8, Failures: 0` — BUILD SUCCESS | [`mvn-verify-start.txt`](results/mvn-verify-start.txt) |
| Мөрийн хамралт | 18/18 (100%), `LINE_MISSED = 0` | [`jacoco-start.csv`](results/jacoco-start.csv) |
| Салааны хамралт | 15/16 (`BRANCH_MISSED = 1`) | [`jacoco-start.csv`](results/jacoco-start.csv) |
| PIT | `Generated 31 mutations Killed 23 (74%)` | [`pit-start.txt`](results/pit-start.txt) |

100% мөрийн хамралттай, бүх тест ногоон байсан ч код спецификациас гурван газар зөрж байв.

## 3. Branch protection

`main` дээр ruleset идэвхтэй (PR шаардлагатай, `build` status check заавал, required approvals 0, force push хориглосон, bypass жагсаалт хоосон). Шууд push татгалзсан
нотолгоо — [`results/direct-push-rejected.txt`](results/direct-push-rejected.txt):

```text
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] HEAD -> main (push declined due to repository rule violations)
```

## 4. PR #1 — спецификацийн тестүүд алдааг илчилсэн

- PR: [Munkhjin12/lab16#1](https://github.com/Munkhjin12/lab16/pull/1) — merged
- Улаан CI: [run 50481164161](https://github.com/Munkhjin12/lab16/actions/runs/50481164161)
- Ногоон CI: [run 50481389931](https://github.com/Munkhjin12/lab16/actions/runs/50481389931)
- Review (3 inline сэтгэгдэл): [pullrequestreview-6423211796](https://github.com/Munkhjin12/lab16/pull/1#pullrequestreview-6423211796)

Улаан гаралт [`results/mvn-test-red.txt`](results/mvn-test-red.txt):
`Tests run: 36, Failures: 11, Errors: 0, Skipped: 0` (Checkstyle: `0 Checkstyle violations`).
11 унасан тест нь кодын **3 өөр байрлалын** алдаанаас үүдсэн.

### Алдааны хүснэгт

| № | Мөр / код (starter) | Спецификаци | Барьсан тест — `expected / but was` (`mvn-test-red.txt`) | Төрөл | Засвар |
|---|---|---|---|---|---|
| 1 | `TicketPricing.java:36` `if (age <= 6)` | 0–5 нас 0₮, 6–17 нас 5000₮ | `basePriceAtBoundaries` (6 → 5000): `expected: <5000> but was: <0>` | Зааг (off-by-one) | `age <= 5` |
| 2 | `TicketPricing.java:42` `if (age > 65)` | 65–120 нас 4000₮ | `basePriceAtBoundaries` (65 → 4000): `expected: <4000> but was: <10000>` | Зааг (off-by-one) | `age >= 65` |
| 3 | `TicketPricing.java:55` `price + price / 20` | weekend үед суурь дээр 20% нэмэгдэл | `finalPriceCombinations` (30, true, 1 → 12000): `expected: <12000> but was: <10500>` | Буруу тогтмол (5% ≠ 20%) | `price + price / 5` |

Бүх 11 улаан тохиолдлын бодит гаралт ба шалтгаан:

| Тохиолдол | Хүлээгдэх / бодит | Алдаа |
|---|---|---|
| `basePrice(6)` | `<5000>` / `<0>` | #1 |
| `basePrice(65)` | `<4000>` / `<10000>` | #2 |
| `finalPrice(30, true, 1)` | `<12000>` / `<10500>` | #3 |
| `finalPrice(12, true, 1)` | `<6000>` / `<5250>` | #3 |
| `finalPrice(70, true, 1)` | `<4800>` / `<4200>` | #3 |
| `finalPrice(30, true, 9)` | `<12000>` / `<10500>` | #3 |
| `finalPrice(30, true, 10)` | `<10200>` / `<8925>` | #3 |
| `finalPrice(12, true, 10)` | `<5100>` / `<4462>` | #3 (+ `int` таслалт) |
| `finalPrice(70, true, 10)` | `<4080>` / `<3570>` | #3 |
| `finalPrice(65, true, 1)` | `<4800>` / `<10500>` | #2 + #3 |
| `finalPrice(6, true, 10)` | `<5100>` / `<0>` | #1 (#3-ыг далдалсан) |

Алдаа тус бүрийг зөвхөн `src/main`-ийг өөрчилсөн тусдаа commit-оор зассан
(#1 — `56c411a`, #2 — `6425dca`, #3 — `51d3cdf`). Засварын дараа
[`results/mvn-verify-fixed.txt`](results/mvn-verify-fixed.txt):

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 36, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

Засварын дараах JaCoCo хамралт мөр 18/18 (100%), салаа 16/16 (100%) байв.

## 5. PR #2 — mutation testing (`feature/mutation`)

[PR #2](https://github.com/Munkhjin12/lab16/pull/2) нь PIT-ийн хоёр бие даасан ажиллуулалт болон энэ тайланг агуулна.

| Ажиллуулалт | Код / тест | Generated | Killed | Survived | Score | Эх файл |
|---|---|---|---|---|---|---|
| Start | алдаатай код, 8 тест | 31 | 23 | 8 | **74%** | [`pit-start.txt`](results/pit-start.txt) |
| Before | засварласан код, 36 тест | 31 | 31 | 0 | **100%** | [`pit-before.txt`](results/pit-before.txt) |
| After | засварласан код, 36 тест (давтан) | 31 | 31 | 0 | **100%** | [`pit-after.txt`](results/pit-after.txt) |

Before → After: өөрчлөлт 0 пункт (31/31 → 31/31). Start → After: +8 устгасан мутант, 74% → 100%
(+26 пункт). Start нь засварын өмнөх код дээр ажилласан тул энэ харьцуулалт тест + засварын
нийлбэр нөлөөг харуулна.

Mutator бүрээр (`STRONGER` багц):

| Mutator | Start | Before / After |
|---|---|---|
| ConditionalsBoundaryMutator | 2/7 (29%) | 7/7 |
| RemoveConditionalMutator_ORDER_IF | 6/7 (86%) | 7/7 |
| RemoveConditionalMutator_ORDER_ELSE | 6/7 (86%) | 7/7 |
| MathMutator | 3/4 (75%) | 4/4 |
| PrimitiveReturnsMutator | 4/4 | 4/4 |
| RemoveConditionalMutator_EQUAL_IF / EQUAL_ELSE | 1/1, 1/1 | 1/1, 1/1 |

### Яагаад амьд мутант үлдээгүй вэ (PIT тайлангаас бодит жишээ)

PR #1-ийн зааг тестүүд аль хэдийн бүх мутантыг устгасан тул Хэсэг 4-т нэмэлт тест
шаардлагагүй болсон — даалгаварт зөвшөөрсөн «бүгд үхсэн бол тайлбарла» нөхцөл.
`target/pit-reports/.../TicketPricing.java.html`-ийн «Killed by» талбараас:

| Мөр | Код | Мутант | Устгасан тест |
|---|---|---|---|
| 36 | `age <= 5` | changed conditional boundary (`<=` → `<`) | `basePriceAtBoundaries` (age 5) |
| 39 | `age <= 17` | changed conditional boundary | `basePriceAtBoundaries` (age 17) |
| 42 | `age >= 65` | changed conditional boundary (`>=` → `>`) | `basePriceAtBoundaries` (age 65) |
| 33 | `age > 120` | changed conditional boundary | `basePriceAtBoundaries` (age 120) |
| 50 | `groupSize < 1` | changed conditional boundary | `finalPriceCombinations` (groupSize 1) |
| 55 | `price + price / 5` | Replaced integer addition with subtraction; division with multiplication | `finalPriceCombinations` (12, true, 1 → 6000) |
| 58 | `price * 85 / 100` | Replaced multiplication with division; division with multiplication | `finalPriceCombinations` (30, false, 10 → 8500) |
| 42 | `age >= 65` | removed conditional — replaced with true | `basePriceAtBoundaries` (age 64) |

Boundary мутант зөвхөн зааг утга дээр өөр үр дүн өгдөг тул starter-ийн дунд утгатай тестүүд
(3, 12, 30, 70 нас) тэдгээрийг ялгаж чадаагүй (29%). MathMutator-ийг starter-ийн
`weekendCostsMore` (`>` л шалгадаг сул assert) алгасдаг байсан бол яг утга шалгадаг
`assertEquals` тест устгасан. 31 мутант бүрийг ядаж нэг тест бодитоор ялгасан тул
тэнцүү (equivalent) мутант байхгүй.

## 6. Дүгнэлт

> Энэ дүгнэлтийг AI туслах (Claude Code) бодит үр дүнд тулгуурлан бэлтгэсэн.

Javadoc спецификациас гаргасан BVA зааг утгууд (5/6, 64/65) хоёр off-by-one алдааг шууд
барьсан бол яг утга шалгадаг EP хослолын тестүүд weekend нэмэгдлийн буруу тогтмолыг (5%
биш 20%) илрүүлсэн. Starter-ийн 8 тест ангиудын дунд утгыг (3, 12, 30, 70 нас) ашигладаг
байсан тул зааг дээр амьдардаг алдаануудыг хэзээ ч гүйцэхгүй байв. Тэдгээрийн
`weekendCostsMore` тест зөвхөн үнэ өссөн эсэхийг шалгаж, хэмжээг шалгаагүй тул 5%-ийн
нэмэгдлийг ч зөв гэж хүлээн авсан. Иймээс мөрийн хамралт 18/18 (100%) байсан ч гурван алдаа
нуугдсаар байсан нь хамралт зөвхөн кодыг ажиллуулсныг, харин шалгасныг хэлдэггүйг харуулав.
Mutation score нь үүнийг тоогоор илэрхийлсэн: ижил 100% хамралттай starter 31 мутантын 23-ыг
(74%) л устгаж, boundary мутантын 7-оос 2-ыг л барьсан. Спецификацийн 36 тест ба засварын
дараа score 31/31 (100%) болж, бүх boundary ба math мутантыг тодорхой зааг тест устгасан.
Улаан тест түрүүлж, засвар тус бүр тусдаа commit-оор орсон нь алдаа бүрийг тест, мөр,
засвартай нь холбож мөшгөх боломжийг өгсөн. Бодит ажилд энэ урсгалыг шаардлагаас тест
дизайн гаргах, CI-д хамралтын хаалга тавих, гол логик дээр үе үе PIT ажиллуулж тестийн сохор
цэгийг хэмжих байдлаар хэрэглэж болно. Ингэснээр «тест ногоон» гэдгийг «код зөв» гэдэгтэй
андуурах эрсдэл буурна.

## Төслийг ажиллуулах

```bash
mvn -B clean verify
mvn -B test-compile org.pitest:pitest-maven:mutationCoverage   # тайлан: target/pit-reports/index.html
```

## Файлууд

`results/`: `versions.txt`, `mvn-verify-start.txt`, `jacoco-start.csv`, `pit-start.txt`,
`direct-push-rejected.txt`, `mvn-test-red.txt`, `mvn-verify-fixed.txt`, `pit-before.txt`, `pit-after.txt`.
