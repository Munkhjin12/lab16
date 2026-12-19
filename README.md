# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

**Л.Мөнхжин (B242270094)** · F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест

## Орчны хувилбар

[Java, Maven-ийн бодит гаралт](results/versions.txt).

## Тест дизайн ба эхний хэмжилт

[EP, BVA болон JUnit тестийн төлөвлөгөө](test-design.md) нь `TicketPricing.java`-ийн Javadoc спецификацид тулгуурласан 28 тохиолдлыг агуулна. Starter-ийн 8 тест бүгд ногоон байсан. JaCoCo мөрийн хамралт 18/18 (100%), салбарын хамралт 15/16 байв. PIT 31 мутантаас 23-ыг устгасан (74%).

## PR #1 — Спецификацийн тестүүдээр илрүүлсэн алдаа

| № | Starter-ийн мөр ба код | Спецификаци | Барьсан тест ба бодит expected/actual | Төрөл |
|---|---|---|---|---|
| 1 | 36 — `age <= 6` | 6–17 нас 5000₮ | `basePriceAtBoundaries(6)`: `expected: <5000> but was: <0>` | Зааг |
| 2 | 42 — `age > 65` | 65–120 нас 4000₮ | `basePriceAtBoundaries(65)`: `expected: <4000> but was: <10000>` | Зааг |
| 3 | 55 — `price + price / 20` | Weekend нэмэгдэл 20% | `finalPriceCombinations(30, true, 1)`: `expected: <12000> but was: <10500>` | Буруу тогтмол |

- [PR #1](https://github.com/Munkhjin12/lab16/pull/1)
- [RED CI](https://github.com/Munkhjin12/lab16/actions/runs/50481164161): 36 тестээс 11 нь унасан; гурван тусдаа алдаа.
- [RED гаралт](results/mvn-test-red.txt), [засварын дараах verify](results/mvn-verify-fixed.txt): 36 тест бүгд амжилттай, coverage check ногоон.
- [Main branch-ийн шууд push татгалзсан нотолгоо](results/direct-push-rejected.txt).

## Төслийг ажиллуулах

```bash
mvn -B clean verify
mvn -B test-compile org.pitest:pitest-maven:mutationCoverage
```

Техникийн ажлын жишиг хувилбарт Claude Code болон Codex ашигласан.
