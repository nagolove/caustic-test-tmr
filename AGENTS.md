# Тест-проект caustic

Тест фреймворка caustic (munit). Исходники — src/, конфиг сборки —
bld.tl (после правки: `cyan build` в этом каталоге → bld.lua).
Сборка и запуск: `~/caustic/koh make` и `~/caustic/koh run --no-reset`
(не голый make). Фреймворк: ~/caustic/src, зависимости: modules_linux.
Регистрация теста — в ~/caustic/selftest.lua (сделает `koh unit`).
Подробности: ~/caustic/AGENTS.md (если каталог на месте).
