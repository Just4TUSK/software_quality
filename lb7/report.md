# Лабораторна робота №7

## Статичний аналіз коду та автоматизація перевірок якості за допомогою GitHub Actions

**Виконав:** Радомський Дмитро Миколайович

**Група:** 6.1213-2пі

**Дата:** 16.12.2026

## Середовище тестування
- Node.js:
- npm:
- ESLint:
- Vitest:
- Репозиторій:
- Гілка: lb7

## Статичний аналіз
Файл: src/order-utils.js
| Правило | Проблема | Виправлення |
|---|---|---|
| no-unused-vars | 'temporaryDiscount' is assigned a value but never used | Видалення зайвого параметра |
| no-unused-vars | 'shippingCost' is defined but never used | Замінити deliveryCost |
| no-undef | 'deliveryCost' is not defined | Видалення з коду |

| Етап | Errors | Warnings |
 |---|---|---|
| До виправлення | 3 | 0 |
| Після виправлення | 0 | 0 |
## Результати тестування
| Функція | Test Data | Expected | Actual | Result |
 |---|---|---|---|---|
| calculateOrderTotal | 100, 3 | 300 | 300 | PASS |
| calculateOrderWithDelivery | 300, 100 | 400 | 400 | PASS |

## Continuous Integration
Workflow: Code Quality
| Етап | Expected | Actual | Workflow Run (URL) |
|---|---|---|---|
| Початковий запуск | Success | Success | https://github.com/Just4TUSK/software_quality/actions/runs/49777881171 |
| Контрольоване порушення | Failure | Failure | https://github.com/Just4TUSK/software_quality/actions/runs/49778727490 |
| Після виправлення | Success | Success | https://github.com/Just4TUSK/software_quality/actions/runs/49777881171 |

## Аналіз невдалого запуску
- Step, що завершився невдало: Run ESlint
- Правило ESLint: no-unused-vars
- Причина порушення: 'unusedValue' is assigned a value but never used
- Чому наступний Step не виконався: ВОни були пропущені, бо минулий процес закінчив свою роботу з помилкою.
- Спосіб виправлення: Видалення невикористовуваної змінної

## Pull Request
Посилання: https://github.com/Just4TUSK/software_quality/pull/6
Результат Checks: ![img.png](img.png)
