## **Принцип работы**
* Интерфейс — `RecommendationRuleSet` -> `Optional<RecommendationDto> check(UUID userId)`.
* Каждое правило — отдельный `@Component`.
* `RecommendationService` инжектит `List<RecommendationRuleSet>`, вызывает все,
  собирает непустые `Optional` через `flatMap(Optional::stream)` → `List<ProductDto>`
*  Если ни одно правило не сработало -> `recommendations: []`
*  Все условия внутри одного правила объединяются логическим «И»;
  «ИЛИ» — буквальное логическое ИЛИ между подусловиями
## **Общие понятия**
* Клиент использует продукт типа X _тогда и только тогда, когда_ в `transactions` есть хотя бы одна транзакция
  по продукту этого типа (проверка: `COUNT(*) > 0`, в коде — `isUsedProductType`)
* Сумма пополнений/трат по типу = `SUM(amount)` по `JOIN transactions + products`
  с фильтром `user_id`, `product.type`, `transaction.type`
* Типы продуктов: `DEBIT`, `CREDIT`, `INVEST`, `SAVING`
* Типы транзакций: `DEPOSIT` (пополнение), `WITHDRAW` (трата)
# Правила
### Правило 1 — Invest 500
* **ID:** `147f6a0f-3b91-413b-ab99-87f081d60d5a`
* **Условия (все И):**
  1. `hasDebit` — есть хотя бы один продукт типа DEBIT
  2. `!hasInvest` — нет продуктов типа INVEST
  3. `sumSavingDeposit > 1000` — сумма пополнений по SAVING больше 1000 ₽
* **В коде:** `InvestFiveHundredRule`
* **Формула:** `hasDebit && !hasInvest && sumSavingDeposit > 1000`
* **Тестовый пользователь:** `cd515076-5d8a-44be-930e-8d4fcb79f42d`

### Правило 2 — Top Saving
*  **ID:** `59efc529-2fff-41af-baff-90ccd7402925`
*  **Условия (все И):**
  1. `hasDebit` — есть хотя бы один продукт типа DEBIT
  2. `(sumDebitDeposit >= 50000) || (sumSavingDeposit >= 50000)`
     — сумма пополнений по DEBIT ≥ 50 000 ₽ **ИЛИ** по SAVING ≥ 50 000 ₽
  3. `sumDebitDeposit > sumDebitWithdraw`
     — пополнения по DEBIT больше трат по DEBIT
* **В коде:** `TopSavingRule`
* **Формула:** `hasDebit && (sumDebitDeposit >= 50000 || sumSavingDeposit >= 50000) && sumDebitDeposit > sumDebitWithdraw`
* **Тестовый пользователь:** `d4a4d619-9a0c-4fc5-b0cb-76c49409546b`

### Правило 3 — Простой кредит
* **ID:** `ab138afb-f3ba-4a93-b74f-0fcee86d447f`
* **Условия (все И):**
  1. `!hasCredit` — нет продуктов типа CREDIT
  2. `sumDebitDeposit > sumDebitWithdraw` — пополнения по DEBIT больше трат по DEBIT
  3. `sumDebitWithdraw > 100000` — траты по DEBIT больше 100 000 ₽
* **В коде:** `SimpleCreditRule`
* **Формула:** `!hasCredit && sumDebitDeposit > sumDebitWithdraw && sumDebitWithdraw > 100000`
* **Тестовый пользователь:** `1f9b149c-6577-448a-bc94-16bea229b71a`

## Как добавить новое правило
1. Создать класс с `@Component`, реализующий `RecommendationRuleSet`
2. Реализовать `Optional<RecommendationDto> check(UUID userId)`
3. Вернуть `Optional.of(new ProductDto(name, id, text))` при выполнении условий,
   иначе `Optional.empty()`
4. Сервис подхватит его автоматически через `List<RecommendationRuleSet>`