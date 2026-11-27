# История команды

Событие засчитывается, только если в issue есть ссылка на хеш/PR/review и короткое объяснение.
Парная интеграция засчитывается обоим, если оба указали один хеш/PR и свою роль.

- [ ] атомарные коммиты (по одному от каждого участника)
- [ ] естественный конфликт разрешён: <hash>
- [ ] найдена внутренняя несогласованность: S? сломался после <hash>
- [ ] git bisect: good=<hash>, bad=<hash>, culprit=<hash>
- [ ] решение: fix / revert / подтяжки — <ссылка>
- [ ] rebase: <old> → <new>
- [ ] PR + review: <link>
- [ ] cherry-pick / backport: <link>
- [ ] тег v0.4 и release notes
- [ ] TBD-шаг: короткая ветка, сразу в main — <hash>
- [ ] GitFlow-шаг: release-ветка + backport — <link>

## Рефлексия

3–4 предложения: что было самым трудным, где подтяжки, где настоящее исправление.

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
