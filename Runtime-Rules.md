# Runtime-правила

Runtime-правила работают через интерфейс:

```php
Sholokhov\Featureflag\RuleInterface
```

---

# Встроенные runtime-правила

| Класс | Назначение |
|---|---|
| IsAdminRule | Только администраторы |
| UserIdRule | Ограничение по ID пользователей |
| UserGroupRule | Ограничение по группам |

---

# Регистрация runtime-правил

```php
use Bitrix\Main\Loader;
use Sholokhov\Featureflag\ServiceProvider;
use Sholokhov\Featureflag\Rules\IsAdminRule;
use Sholokhov\Featureflag\Rules\UserGroupRule;
use Sholokhov\Featureflag\Rules\UserIdRule;

Loader::includeModule('sholokhov.featureflag');

ServiceProvider::getRuleRegistry()
    ->register(new IsAdminRule(
        supportedCodes: ['admin.dashboard.v2'],
    ))
    ->register(new UserIdRule(
        userIds: [1, 15, 42],
        supportedCodes: ['crm.application.v2'],
    ))
    ->register(new UserGroupRule(
        groupIds: [1, 8],
        supportedCodes: ['catalog.fast-filter'],
    ));
```
