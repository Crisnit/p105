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

```mermaid
gitGraph
  commit id: "0bcfaaf init"
  commit id: "fd413f1 v0.3"
  commit id: "b2989df framework"
  commit id: "213d6c0 add-key"
  commit id: "446dea6 api-key"

  branch canon/v1
  commit id: "2dd6eeb canon-v1"
  checkout main
  merge canon/v1 id: "a1f79aa PR#1"

  branch scene/agamaliev223
  commit id: "9413d0f split-scenes"
  branch chore/index-authors
  checkout scene/agamaliev223
  commit id: "ef0a01b scene-01"

  checkout main
  branch scene/vyach04
  commit id: "55b3f1f scene-02"
  commit id: "ed26817 ladder"

  checkout main
  branch scene/aspdp
  commit id: "c50fa6c scene-03"

  checkout main
  branch scene/crisnit
  commit id: "c2618be scene-04"

  checkout main
  branch scene/unagamak
  commit id: "39a04cf scene-06"

  checkout main
  commit id: "dd94d64 scene-04-main"

  branch scene/flashiknet
  commit id: "3496478 scene-07"
  checkout main
  merge scene/flashiknet id: "1f726a2 PR#4"

  checkout scene/agamaliev223
  merge main id: "5a46de0 merge-main"

  checkout chore/index-authors
  merge main id: "e0e28e0 merge-main"

  checkout scene/vyach04
  merge main id: "dc76a7a merge-main"

  checkout scene/aspdp
  merge main id: "89f5d28 merge-main"

  checkout scene/unagamak
  merge main id: "94e98d5 merge-main"

  checkout main
  merge scene/agamaliev223 id: "d799c56 PR#5"

  checkout scene/vyach04
  merge main id: "1196d8b merge-main"

  checkout scene/aspdp
  commit id: "221ef8c lange-departure"
  merge main id: "68e6d0b merge-main"

  checkout scene/crisnit
  merge main id: "7b4e5c3 merge-main"

  checkout scene/unagamak
  commit id: "bc7187a review-fixes"
  merge main id: "8cc2c3f merge-main"

  checkout main
  branch scene/koborochka
  commit id: "32ef65b scene-05"
  commit id: "fea9d43 lamp-canon"

  checkout main
  merge scene/vyach04 id: "7c4769a PR#7"

  checkout scene/aspdp
  commit id: "48df7b1 scene-03-2"
  merge main id: "32be5bd merge-main"

  checkout scene/koborochka
  merge main id: "99edb0f merge-main"

  checkout scene/unagamak
  commit id: "44ac075 phase-D"
  merge main id: "e7c8092 merge-main"

  checkout main
  merge scene/aspdp id: "0c33ea7 PR#3"

  merge scene/crisnit id: "3f0ec7a PR#8"

  merge scene/koborochka id: "83654e4 PR#9"

  checkout scene/unagamak
  merge main id: "b9cb529 merge-main"

  checkout main
  merge scene/unagamak id: "8264be5 PR#6"

  branch scene/flashiknet-intervention
  commit id: "590d3c2 protocol-canon"

  checkout main
  merge chore/index-authors id: "87a4629 PR#2"

  merge scene/flashiknet-intervention id: "785a276 PR#11"

  commit id: "9373d27 fix-s4"
  commit id: "37d5f8f release-v0.4" tag: "v0.4"

  branch histfix/history-update
  commit id: "75839f7 history-checklist"
  checkout main
  merge histfix/history-update id: "8b98b8a PR#12"
```
