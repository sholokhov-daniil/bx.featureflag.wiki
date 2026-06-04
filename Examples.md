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