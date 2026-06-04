# UI-стратегии

Стратегии используются для ограничения доступа через административный интерфейс.

## Встроенные стратегии

| Код | Назначение |
|---|---|
| ip_list | Список IP |
| ip_range | Диапазон IP |
| user_ids | ID пользователей |
| user_groups | Группы пользователей |
| site_ids | ID сайтов |

---

## Принцип работы стратегий

Стратегии работают по принципу:

```text
OR
```

Если хотя бы одна стратегия вернула `true`, пользователь получает доступ.

Это позволяет:
- открывать фичу тестировщикам
- ограничивать rollout по IP
- постепенно расширять аудиторию

---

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

# Типовые сценарии использования

---

## Rollout новой CRM карточки

```php
if (Feature::isEnabled('crm.card.v2')) {
    $this->renderNewCard();
} else {
    $this->renderOldCard();
}
```

---

## Ограничение API

```php
Feature::require('api.partner-access');
```

---

## Временное отключение функционала

```php
if (Feature::isDisabled('search.v2')) {
    return;
}
```

---

## A/B тестирование

```php
if (Feature::any([
    'checkout.v2',
    'checkout.ab-test',
])) {
    $this->renderNewCheckout();
}
```

---

## Runtime-доступ для администраторов

```php
ServiceProvider::getRuleRegistry()
    ->register(new IsAdminRule());
```

---

## Rollout через HTTP-заголовок

```text
X-Feature-Token: beta
```
