# Почта-Доктор

**Открыть: [staxbern.github.io/mail-doctor](https://staxbern.github.io/mail-doctor/)**

Проверка почтовых DNS-записей домена через Cloudflare DNS-over-HTTPS: MX, SPF, DMARC и DKIM по выбранному селектору. Показывает записи, статусы и что исправить.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **Домен**: нормализация (можно вставить `https://.../path`), валидация, NXDOMAIN-ошибка.
- **MX**: список серверов по приоритету; различает настоящие MX, отсутствие MX и Null MX (`0 .`).
- **SPF**: ищет TXT `v=spf1`; разбирает механизм `all`: `-all` и `~all` — ок, `?all` — замечание, `+all` — опасно (не защищает домен), отсутствие `all` — замечание; предупреждает, если `include` больше 8.
- **DMARC**: ищет TXT `_dmarc` `v=DMARC1`; разбирает `p`: `reject` и `quarantine` — ок, `p=none` — замечание (мониторинг без блокировки), отсутствие или нестандартная политика — замечание; учитывает `pct`.
- **DKIM** (опционально): селектор из поля (буквы, цифры, дефис, точка, подчёркивание); ищет TXT `<selector>._domainkey.<domain>`, проверяет `v=DKIM1` и тег `p=`: непустой ключ — ок, пустой `p=` — ключ отозван.
- **Вердикт**: «Почтовые записи настроены хорошо» / «Почта работает, но есть что улучшить» / «Найдены проблемы» + список проблемных пунктов.
- **4 карточки** с записями (моно) и объяснением; блок «Что делать» с порядком настройки SPF/DKIM → DMARC p=none → quarantine/reject и предупреждением не удалять старые записи.
- Примеры доменов: google.com, github.com, yandex.ru, example.com. Запросы идут напрямую в Cloudflare DoH из браузера, ничего не сохраняется.
- Один статический `index.html`, без бэкенда и сборки.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), `sitemap.xml`, `robots.txt`, `llms.txt`.

## Проверка

- Playwright (1280×1000 и 390×844): google.com → «Почтовые записи настроены хорошо» (MX есть, SPF ~all, DMARC reject, DKIM не проверялся); github.com → хорошо (SPF ~all, DMARC quarantine); yandex.ru → «есть что улучшить» (SPF без all, DMARC p=none); example.com → хорошо (Null MX, SPF -all, DMARC reject); example.com с селектором `default` → замечание по DKIM (ключ отозван, `v=DKIM1; p=`); невалидный домен и селектор дают подсказки; несуществующий домен → «Домен не найден» (NXDOMAIN); кнопка-пример google.com работает; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [DNS-Доктор](https://staxbern.github.io/dns-doctor/), [IPv6-Доктор](https://staxbern.github.io/ipv6-doctor/), [Часы-Доктор](https://staxbern.github.io/tools/clock-doctor.html).
- [Утечка-Доктор](https://staxbern.github.io/tools/leak-doctor.html), [Сейф-Мастер](https://staxbern.github.io/tools/vault-master.html), [Приватность-Доктор](https://staxbern.github.io/privacy-doctor/).
- [Все проекты](https://staxbern.github.io/tools/).

## Лицензия

MIT.
