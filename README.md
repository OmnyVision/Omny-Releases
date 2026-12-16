# Omny

Omny собирает метрики и журналы с серверов, хранит историю и помогает находить причины сбоев.

[Скачать последний стабильный релиз](https://github.com/OmnyVision/Omny-Releases/releases/latest) · [Все версии](https://github.com/OmnyVision/Omny-Releases/releases) · [Подать заявку на участие](https://github.com/OmnyVision/Omny-Releases/issues/new?template=contributor.yml)

## Какой файл выбрать

| Файл в разделе Assets | Назначение |
| --- | --- |
| `omny-agent-<версия>-linux-amd64` | Агент для Linux x86-64 без Docker |
| `omny-<компонент>-<версия>-linux-amd64.tar.gz` | Образ компонента для загрузки через `docker load -i <файл>` |
| `SHA256SUMS.txt` | Контрольные суммы файлов этого выпуска |

Скачайте нужные файлы и `SHA256SUMS.txt` из одной версии в отдельную папку. В Linux откройте эту папку и выполните `sha256sum --check --ignore-missing SHA256SUMS.txt`. Убедитесь, что для каждого скачанного файла появилась отметка `OK`.

Архивы **Source code**, которые добавляет GitHub, содержат только материалы этого публичного репозитория. Сборки Omny находятся в разделе **Assets**.

## Хотите стать контрибьютором?

[Оставьте заявку на GitHub](https://github.com/OmnyVision/Omny-Releases/issues/new?template=contributor.yml). Расскажите, что хотите улучшить в Omny и с какой задачи готовы начать. Заявка видна всем. Не публикуйте личные контакты, ключи или данные своей инфраструктуры.

Команда рассматривает заявки вручную. После приглашения можно открыть [репозиторий проекта Omny](https://github.com/OmnyVision/Omny). До получения доступа GitHub может показать страницу 404.
