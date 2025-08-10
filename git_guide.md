# Подробный гайд по работе с Git для разработки отдельного функционала приложения

В этом гайде мы разберём процесс работы с Git на примере разработки отдельного функционала — скажем, добавления новой фичи "авторизация через OAuth" в веб-приложении. Мы будем работать локально, начиная от клонирования репозитория, заканчивая пушем изменений в удалённый репозиторий (предполагаем, что это GitHub, с основной веткой `main`).

**Важные предпосылки:**
- У вас есть доступ к репозиторию (например, `git@github.com:team/project.git`).
- Мы используем HTTPS или SSH для удалённого доступа (рекомендую SSH для безопасности).
- Всегда работайте в feature-ветке, а не в `main`.
- Перед пушем убедитесь, что история коммитов чистая (без "fix typo" коммитов).
- Используйте инструменты вроде VS Code с Git интеграцией для удобства, но команды ниже — CLI.

## Этап 1: Клонирование репозитория и подготовка к работе

**Задача программиста**: Скачать копию центрального репозитория локально, чтобы начать разработку. Это первый шаг для нового члена команды — получить актуальный код проекта.

**Как помогает Git**: Git позволяет создать полную локальную копию репозитория с историей, ветками и коммитами. Это обеспечивает автономную работу без интернета, а клонирование гарантирует, что вы стартуете с последней версией `main`. Современный подход: всегда клонируйте, а не форкайте, если вы в команде (форк — для open-source вклада).

**Команды Git**:
1. Клонируйте репозиторий:
   ```
   git clone git@github.com:team/project.git
   ```
   (Если используете HTTPS: `git clone https://github.com/team/project.git`. Если репозиторий приватный, Git запросит credentials.)
   
2. Перейдите в директорию проекта:
   ```
   cd project
   ```

3. Проверьте статус (чтобы убедиться, что всё чисто):
   ```
   git status
   ```

**Результат работы команд**:
- После `git clone`: Создаётся локальная директория `project` с полным репозиторием. Git автоматически checkout'ит основную ветку (`main`), и вы увидите сообщение вроде "Cloning into 'project'... done.".
- После `cd project` и `git status`: Вывод: "On branch main. Your branch is up to date with 'origin/main'. nothing to commit, working tree clean." — это значит, что локальный репозиторий готов к работе, нет несохранённых изменений.

## Этап 2: Создание feature-ветки для разработки функционала

**Задача программиста**: Создать отдельную ветку для работы над фичей "OAuth авторизация", чтобы не загрязнять основную ветку `main`. Здесь вы начнёте писать код для новой функциональности (например, добавить endpoint в API и UI компонент).

**Как помогает Git**: Ветки в Git — это лёгкий способ изолировать изменения. Feature-ветки (по Git Flow или современному trunk-based development) позволяют параллельно разрабатывать фичи без влияния на стабильный код. Это предотвращает конфликты и упрощает ревью.

**Команды Git**:
1. Убедитесь, что вы на `main` и обновите её с удалённого репозитория (pull для актуальности):
   ```
   git checkout main
   git pull origin main
   ```

2. Создайте новую ветку от `main` (название ветки должно быть описательным, например, `feature/oauth-auth`):
   ```
   git checkout -b feature/oauth-auth
   ```

3. Проверьте, что вы на новой ветке:
   ```
   git branch
   ```

**Результат работы команд**:
- После `git pull`: Вывод: "Already up to date." или скачивание изменений, если они были. Локальная `main` теперь синхронизирована с удалённой.
- После `git checkout -b`: Git создаст ветку и переключится на неё. Вывод: "Switched to a new branch 'feature/oauth-auth'".
- После `git branch`: Вы увидите список веток с `* feature/oauth-auth` (звёздочка указывает текущую ветку). Теперь все изменения будут в этой изолированной ветке.

## Этап 3: Написание кода, добавление изменений и создание начальных коммитов

**Задача программиста**: Написать основной код для фичи (например, создать файл `oauth_controller.js` с логикой авторизации и обновить `app.js`). Сделать коммит для фиксации прогресса.

**Как помогает Git**: Git отслеживает изменения файлов, позволяя коммитить "снимки" состояния. Это создаёт историю, которую можно откатить или просмотреть. Современный подход: делайте маленькие, атомарные коммиты с ясными сообщениями (conventional commits, например, "feat: add OAuth endpoint").

**Команды Git**:
1. Добавьте новые/изменённые файлы в staging area (используйте `git add .` для всех, но лучше selectively):
   ```
   git add oauth_controller.js app.js
   ```

2. Создайте коммит с описательным сообщением:
   ```
   git commit -m "feat: implement OAuth authorization endpoint"
   ```

3. Проверьте статус и лог:
   ```
   git status
   git log --oneline --graph
   ```

**Результат работы команд**:
- После `git add`: Файлы перемещаются в staging. `git status` покажет: "Changes to be committed: (new file: oauth_controller.js, modified: app.js)".
- После `git commit`: Изменения фиксируются. Вывод: "[feature/oauth-auth abc1234] feat: implement OAuth authorization endpoint. 2 files changed, 50 insertions(+)".
- После `git log`: Вы увидите граф истории, например:
  ```
  * abc1234 (HEAD -> feature/oauth-auth) feat: implement OAuth authorization endpoint
  * def5678 (origin/main, main) Previous commit in main
  ```
  Теперь фича частично реализована и сохранена в истории ветки.

## Этап 4: Внесение небольших корректировок и дополнительных коммитов

**Задача программиста**: После тестирования внести мелкие правки (например, исправить баг в OAuth callback, добавить комментарии в код, обновить README). Это имитирует итеративную разработку.

**Как помогает Git**: Git позволяет делать множественные коммиты для фиксации каждого шага. Это полезно для отладки, но перед пушем мы объединим их, чтобы избежать "шумной" истории (современный подход: keep history clean).

**Команды Git**:
1. Внесите изменения в файлы, затем добавьте их:
   ```
   git add oauth_controller.js README.md
   ```

2. Создайте коммит для первой правки:
   ```
   git commit -m "fix: handle OAuth callback errors"
   ```

3. Внесите следующую правку и коммит:
   ```
   git add oauth_controller.js
   git commit -m "docs: add comments to OAuth functions"
   ```

4. Проверьте лог:
   ```
   git log --oneline --graph
   ```

**Результат работы команд**:
- После каждого `git commit`: Новый коммит добавляется в ветку. Например, вывод для второго: "[feature/oauth-auth def5678] fix: handle OAuth callback errors. 1 file changed, 10 insertions(+)".
- После `git log`: История вырастет:
  ```
  * ghi9012 (HEAD -> feature/oauth-auth) docs: add comments to OAuth functions
  * jkl3456 fix: handle OAuth callback errors
  * abc1234 feat: implement OAuth authorization endpoint
  * def5678 (origin/main, main) Previous commit
  ```
  Теперь у вас несколько мелких коммитов, отражающих итерации, но они ещё не в удалённом репозитории.

## Этап 5: Объединение корректировок в более общее исправление (squash и rebase)

**Задача программиста**: Перед пушем объединить мелкие коммиты в один-два coherentных (например, squash "fix" и "docs" в основной "feat" коммит). Это очистит историю.

**Как помогает Git**: Интерактивный rebase позволяет перестраивать историю: squash (объединять) коммиты, edit сообщения. Современный подход: используйте rebase вместо merge для линейной истории, чтобы избежать "merge commit noise".

**Команды Git**:
1. Запустите интерактивный rebase для последних 3 коммитов (от HEAD~3):
   ```
   git rebase -i HEAD~3
   ```

   В открывшемся редакторе (vim или nano) измените:
   ```
   pick abc1234 feat: implement OAuth authorization endpoint
   squash jkl3456 fix: handle OAuth callback errors
   squash ghi9012 docs: add comments to OAuth functions
   ```
   Сохраните и выйдите. Затем отредактируйте объединённое сообщение (оставьте "feat: ... " и добавьте детали из squash'ед).

2. Проверьте обновлённый лог:
   ```
   git log --oneline --graph
   ```

**Результат работы команд**:
- После `git rebase -i`: Git объединит коммиты. Вывод в редакторе сообщений: Вы сможете слить описания в одно, например, "feat: implement OAuth authorization endpoint\n\n- Handle callback errors\n- Add comments". Новый коммит заменит старые.
- После `git log`: Чистая история:
  ```
  * mno7890 (HEAD -> feature/oauth-auth) feat: implement OAuth authorization endpoint with fixes and docs
  * def5678 (origin/main, main) Previous commit
  ```
  Теперь ветка имеет один чистый коммит вместо трёх, что упрощает ревью.

## Этап 6: Пуш изменений в центральный репозиторий и подготовка к merge

**Задача программиста**: Отправить feature-ветку в удалённый репозиторий для code review (создать PR на GitHub). После одобрения — мерж в `main`.

**Как помогает Git**: Push позволяет поделиться веткой с командой. Современный подход: пушьте feature-ветку, создавайте PR для ревью, и только после — мерж (с squash или rebase в UI GitHub).

**Команды Git**:
1. Убедитесь, что ветка актуальна (rebase на main, если нужно):
   ```
   git fetch origin
   git rebase origin/main
   ```

2. Пушьте ветку в origin (force with lease для безопасности, если rebase менял историю):
   ```
   git push origin feature/oauth-auth --force-with-lease
   ```
   (Если первый пуш: просто `git push origin feature/oauth-auth`.)

3. Проверьте удалённые ветки:
   ```
   git branch -r
   ```

**Результат работы команд**:
- После `git rebase`: Если конфликты — решите их. Вывод: "Successfully rebased and updated refs/heads/feature/oauth-auth.".
- После `git push`: Вывод: "Branch 'feature/oauth-auth' set up to track remote branch 'feature/oauth-auth' from 'origin'. Everything up-to-date." или загрузка коммитов.
- После `git branch -r`: Вы увидите `origin/feature/oauth-auth` в списке. Теперь на GitHub вы можете создать PR из `feature/oauth-auth` в `main` для ревью. После мержа удалите ветку: `git push origin --delete feature/oauth-auth`.

Этот workflow обеспечит чистый, профессиональный вклад в проект. Если вопросы — спрашивай! Practice на тестовом repo сначала.
