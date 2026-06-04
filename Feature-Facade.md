# API фасада Feature

| Метод | Назначение |
|---|---|
| isEnabled | Проверка доступности |
| isDisabled | Инверсия isEnabled |
| when | Callback-based переключение |
| require | Жёсткая проверка |
| any | Проверка хотя бы одного флага |
| all | Проверка всех флагов |
| getByCode | Получение объекта флага |
| register | Регистрация флага |
| enabled | Включение флага |
| disabled | Отключение флага |
| unRegister | Удаление флага |

---

## Feature::isEnabled()

```php
if (Feature::isEnabled('catalog.fast-filter')) {
    // новая логика
}
```

---

## Feature::isDisabled()

```php
if (Feature::isDisabled('catalog.fast-filter')) {
    // fallback логика
}
```

---

## Feature::when()

```php
Feature::when(
    'checkout.v2',
    enabled: fn() => $this->renderNewCheckout(),
    disabled: fn() => $this->renderOldCheckout(),
);
```

---

## Feature::require()

```php
Feature::require('api.partner-access');
```

---

## Feature::any()

```php
if (Feature::any([
    'search.v2',
    'search.ab-test',
])) {
    $this->useNewSearch();
}
```

---

## Feature::all()

```php
if (Feature::all([
    'checkout.v2',
    'payment.new-form',
])) {
    $this->enableScenario();
}
```

---

## Feature::register()

```php
use Sholokhov\Featureflag\DTO\FeatureFlagPayload;
use Sholokhov\Featureflag\Feature;

$result = Feature::register(new FeatureFlagPayload(
    code: 'personal.cabinet.v2',
    name: 'Новый личный кабинет',
    description: 'Переключение новой версии личного кабинета',
    enabled: false,
));

if (!$result->isSuccess()) {
    throw new RuntimeException(
        implode(', ', $result->getErrorMessages())
    );
}