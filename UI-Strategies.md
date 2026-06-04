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

# Пользовательские UI-стратегии

Если стратегия должна:
- отображаться в UI
- храниться в БД
- участвовать в runtime-проверке

используйте:

```php
FeatureStrategyInterface
```

---

# Пример пользовательской стратегии

```php
<?php

namespace Local\FeatureFlag;

use Bitrix\Main\Error;
use Bitrix\Main\Result;
use Sholokhov\Featureflag\Field\TextField;
use Sholokhov\Featureflag\Strategy\FeatureStrategyInterface;
use Sholokhov\Featureflag\Strategy\StrategyAvailability;

final class HeaderStrategy implements FeatureStrategyInterface
{
    public function getCode(): string
    {
        return 'header_value';
    }

    public function getName(): string
    {
        return 'HTTP-заголовок';
    }

    public function getDescription(): string
    {
        return 'Включает флаг при совпадении значения HTTP-заголовка.';
    }

    public function getAvailability(): StrategyAvailability
    {
        return StrategyAvailability::available();
    }

    public function getFields(): array
    {
        return [
            (new TextField('name'))
                ->setName('Имя заголовка')
                ->setRequired(true),
                
            (new TextField('value'))
                ->setName('Значение')
                ->setRequired(true),
        ];
    }

    public function normalizeConfig(array $config): Result
    {
        $name = trim((string)($config['name'] ?? ''));
        $value = trim((string)($config['value'] ?? ''));

        if ($name === '' || $value === '') {
            return (new Result())
                ->addError(
                    new Error('Заполните имя и значение заголовка')
                );
        }

        return (new Result())->setData([
            'config' => [
                'name' => $name,
                'value' => $value,
            ],
        ]);
    }

    public function isEnabled(
        string $featureCode,
        array $config
    ): bool {
        $serverKey = 'HTTP_' .
            strtoupper(
                str_replace('-', '_', (string)$config['name'])
            );

        return (string)($_SERVER[$serverKey] ?? '')
            === (string)$config['value'];
    }
}
```

---

# Регистрация пользовательской стратегии

```php
use Bitrix\Main\Loader;
use Local\FeatureFlag\HeaderStrategy;
use Sholokhov\Featureflag\ServiceProvider;

Loader::includeModule('sholokhov.featureflag');

ServiceProvider::getStrategyRegistry()
    ->register(new HeaderStrategy());
```