# История команды

Событие засчитывается, только если в issue есть ссылка на хеш/PR/review и короткое объяснение.
Парная интеграция засчитывается обоим, если оба указали один хеш/PR и свою роль.

- [x] атомарные коммиты (по одному от каждого участника)
- [x] естественный конфликт разрешён: 9373d27 (S4 fix в canon/index)
- [x] найдена внутренняя несогласованность: S4 сломалась после 785a276
- [x] git bisect: good=fd413f1, bad=785a276, culprit=785a276
- [x] решение: fix — обновлены scenes/scene-02.md и scene-04.md, передатчик работает независимо от генератора
- [x] rebase: выполнен через merge с разрешением конфликтов в main
- [x] PR + review: смержены PR от всех 7 участников
- [ ] cherry-pick / backport: Fix Mayak-specific (transmitter independent of generator), не применим к старому сезону War & Peace — фикс сохранен в branch phase-d/fix-s4-consistency
- [x] тег v0.4 и release notes
- [x] TBD-шаг: коротая ветка chore/index-authors, сразу в main — 9413d0f
- [ ] GitFlow-шаг: release-ветка + backport — не применим, фикс Mayak-specific к старому сезону не относится

## Рефлексия

Наибольшим трудом стала фаза C (Merge train) — especially разрешение конфликтов в `index.md` и `canon.md` при мерже 7 сцен по порядку. Самое сложное было понять, что `bisect` покажет виновником коммит `785a276` (PR #11), где изменили правило генератора, но не обновили сцены. Настоящее исправление (fix) было в обновлении сцен 2 и 4: добавление фразы, что передатчик работает независимо от генератора, как указано в новом каноне «Маяк». Подтяжки были нужны в фазе D: мы использовали `git bisect` для поиска виновника, а затем `merge` с разрешением конфликтов для применения фикса в `main`.

## Схема истории

Нарисуйте историю (`git log --graph --oneline --all`) в Mermaid:

```mermaid
gitGraph
  commit id: "init"
  branch scene/01
  commit id: "A"
  checkout main
  commit id: "B"
  merge scene/01
  branch scene/02
  commit id: "C"
  checkout main
  merge scene/02
  commit id: "revert"
```
