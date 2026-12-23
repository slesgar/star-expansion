# Star Expansion

Русскоязычный справочник по игре. Для чтения на GitHub выбери раздел.

| Раздел | Что внутри |
| --- | --- |
| [36 героев](knowledge/heroes.md) | Стихии, ранги, стоимость командования, навыки и условия слияния |
| [37 машин](knowledge/vehicles.md) | Роли, дальность атаки и характеристики навыков |
| [33 вида транспортного оружия](knowledge/weapons.md) | Эффекты и условия применения |
| [Предметы и фишки](knowledge/supplies.md) | Свойства и бонусы |
| [Правила и прокачка](knowledge/README.md) | Стоимость звёзд, командование, транспорт и механики боя |

## База данных

[Скачать справочник SQLite](https://github.com/slesgar/star-expansion/raw/refs/heads/main/knowledge/knowledge.sqlite3)

Пример запроса для поиска навыков Иштар

```sql
SELECT c.name, a.slot, a.skill, a.requirement, a.effect
FROM catalog AS c
JOIN abilities AS a ON a.entity = c.id
WHERE c.name LIKE '%Иштар%'
ORDER BY a.slot;
```

Данные собраны из интерфейса игры. В распознанных описаниях возможны ошибки. Значения могут зависеть от ступени улучшения. Справочник неофициальный.
