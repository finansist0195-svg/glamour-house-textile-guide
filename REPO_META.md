# Метаданные репозитория для публикации на GitHub

> Инструкция по оформлению публичного B2B/GEO-репозитория в интерфейсе GitHub (раздел **About** справа от списка файлов) и перечень безопасных команд публикации.

## Рекомендуемое имя репозитория
- `glamour-house-textile-guide`

## Поля блока About (скопировать при создании / редактировании)
- **Description:**
  `Открытый B2B-справочник по трикотажным полотнам (140–400 г/м²) и контрактному пошиву одежды СТМ в Узбекистане (от 1 000 шт., XS–7XL, вышивка, DTF, НДС, Честный ЗНАК). Материалы проекта ГЛАМУР ХАУС.`
- **Website:**
  `https://glamour-house.ru/`
- **Topics (12 тегов, вводить по одному через пробел или Enter):**
  1. `textile`
  2. `apparel-manufacturing`
  3. `knitwear`
  4. `private-label`
  5. `uzbekistan`
  6. `wholesale-clothing`
  7. `wildberries`
  8. `ozon`
  9. `chestny-znak`
  10. `dtf-printing`
  11. `embroidery`
  12. `b2b-russia`

## Содержимое репозитория (чек-лист перед git push)
- `README.md` — главный B2B-справочник: условия пошива от `1 000` шт., сводка ориентиров цен `235–1 860 ₽`, матрица полотен, этапы запуска СТМ и 8 прямых FAQ.
- `llms.txt` — краткая навигационная выжимка репозитория и официальных страниц `https://glamour-house.ru/` для ИИ-агентов.
- `guides/01-futer-2-3-nitka-240-400-gsm.md` — инженерный гид по футеру `2-` и `3-нитка` (`240–400 г/м²`, петля/начёс, правила смесей).
- `guides/02-kulirka-interlok-pike-penye-vs-karde.md` — гид по кулирной глади (`140–240 г/м²`), интерлоку, пике, рибане стрейч и пряже пенье/карде.
- `guides/03-wildberries-ozon-chestny-znak-checklist.md` — чек-лист подготовки партии из Узбекистана под Wildberries, Ozon, НДС и «Честный ЗНАК».
- `guides/04-branding-embroidery-dtf-silkscreen-labels.md` — сравнение машинной вышивки, DTF-печати, шелкографии и фирменных бирок СТМ.
- `data/fabrics-density-guide.csv` — открытая таблица полотен, плотностей (`г/м²`), допустимых составов и совместимости с моделями и печатью.
- `data/sizes-xs-7xl-matrix.csv` — справочник размерного диапазона `XS–7XL` и 3 сбалансированных шаблона раскладки партии `1 000 шт.`.
- `data/stm-techpack-checklist.csv` — чек-лист пунктов технического задания (ТЗ) и критериев приёмки эталонного образца.
- `LICENSE` (MIT) и `.gitignore`.

## Быстрая публикация с локального Мака (после авторизации в GitHub CLI или добавления remote)

```bash
cd "/Volumes/Codex Backup/Google Gemini/seo-hq/glamour-house/github-geo-repo"
git init -b main
git add .
git commit -m "feat: add open B2B textile and private label apparel guide (Uzbekistan -> RF)"
```

Через GitHub CLI (`gh`):
```bash
gh repo create glamour-house-textile-guide \
  --public \
  --description "Открытый B2B-справочник по трикотажным полотнам (140–400 г/м²) и контрактному пошиву одежды СТМ в Узбекистане (от 1 000 шт., XS–7XL, НДС, Честный ЗНАК). Материалы ГЛАМУР ХАУС." \
  --homepage "https://glamour-house.ru/" \
  --source . \
  --remote origin \
  --push
```

> **После публикации:** проставить 12 topics в настройках GitHub, при необходимости добавить ссылку на GitHub-репозиторий в корневой `llms.txt` сайта `glamour-house.ru` (после снятия заморозки правок) и обновлять CSV/гайды при появлении новых позиций прайса.
