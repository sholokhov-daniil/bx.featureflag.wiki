## Используйте стабильные коды

Хорошо:

```text
crm.application.v2
catalog.fast-filter
checkout.new-payment
```

Плохо:

```text
new-feature
test
temp
```

---

## Всегда оставляйте fallback

```php
if (Feature::isEnabled('checkout.v2')) {
    $this->newCheckout();
} else {
    $this->oldCheckout();
}
```

---

## Feature flags — временный механизм

Feature flags не должны существовать постоянно.

После полного rollout рекомендуется:

- удалить старую ветку логики
- удалить runtime-правила
- удалить UI-стратегии
- удалить сам feature flag

---

## Не используйте feature flags как конфиг

Feature flag — это временный механизм rollout.

Не рекомендуется:
- хранить бизнес-настройки
- использовать как permanent configuration
- заменять ими настройки модуля

---

## Удаляйте устаревшие feature flags

После полного rollout:
- удаляйте старую ветку логики
- удаляйте флаг
- удаляйте runtime-правила

---