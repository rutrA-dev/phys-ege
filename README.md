# ЕГЭ Физика · ФИПИ 2026 (151 карточек · 14 разделов · TeX)

Полный кодификатор ЕГЭ по физике 2026 (все 5 Навигаторов ФИПИ) + эталонные обоснования для задачи №26, качественные принципы №21, ловушки №18, константы КИМ и правила погрешностей №19–20.

## Красивый офлайн-рендеринг TeX (KaTeX)
При сборке `.apk` через GitHub Actions скрипт автоматически устанавливает `katex` из `npm` и вшивает его со всеми шрифтами прямо внутрь APK (`www/vendor/katex/`) — формулы рендерятся идеально в формате TeX **полностью без интернета**.

## Сборка `.apk` через Termux за 2 минуты
```bash
mkdir -p ~/ege-phys && cd ~/ege-phys
unzip ~/storage/downloads/ege-phys-fipi-2026-android.zip
git init -b main
git config user.name "ege" && git config user.email "ege@local"
git add -A && git commit -m "init"
gh repo create ege-phys-app --private --source=. --push
gh run watch
gh run download -n ege-phys-fipi-2026-apk -D ~/storage/downloads/ege-phys-apk
```
