## Подключение модуля

```php
use Bitrix\Main\Loader;

Loader::includeModule('sholokhov.featureflag');
```

---

## Регистрация feature flag

```php
use Sholokhov\Featureflag\DTO\FeatureFlagPayload;
use Sholokhov\Featureflag\Feature;

Feature::register(new FeatureFlagPayload(
    code: 'crm.application.v2',
    name: 'Новая карточка заявки',
    description: 'Переключатель новой версии карточки заявки',
    enabled: true,
));
```

---

## Проверка feature flag

```php
use Sholokhov\Featureflag\Feature;

if (Feature::isEnabled('crm.application.v2')) {
    $this->newLogic();
} else {
    $this->oldLogic();
}
```