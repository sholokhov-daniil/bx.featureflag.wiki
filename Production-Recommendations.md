# Production-рекомендации

- выкатывайте новые функции через feature flags
- не удаляйте fallback до полного rollout
- всегда назначайте дату удаления
- регулярно удаляйте просроченные feature flags
- используйте отдельные теги:
    - Release
    - Testing
    - Internal
    - Experimental