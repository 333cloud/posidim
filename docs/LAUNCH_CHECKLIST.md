# ПОСИДИМ — чек-лист подготовки к запуску

Этот документ фиксирует то, что необходимо закрыть до публичного запуска. Пункты с юридическими, платёжными или внешними аккаунтами нельзя считать выполненными только по наличию кода.

## 1. База и инфраструктура

- [ ] Выполнить все миграции в правильном порядке и сохранить журнал выполненных SQL.
- [ ] Проверить RLS для каждой таблицы под двумя независимыми аккаунтами.
- [ ] Проверить Storage buckets, тип доступа, MIME-типы, лимиты и политики удаления.
- [ ] Добавить `posidim://auth/callback`, `posidim://auth/confirm` и `posidim://auth/social` в Supabase Auth → URL Configuration → Redirect URLs; на опубликованном Web URL разрешить `/auth/callback`, `/auth/confirm` и `/auth/social`, проверить каждый маршрут реальным входом.
- [ ] Добавить URL сайта с путями `/auth/callback` и `/auth/confirm` (и адрес локальной web-разработки, если нужен) в Redirect URLs; проверить подтверждение email и восстановление пароля по письму на Android, iOS и Web.
- [ ] Проверить резервное копирование и процедуру восстановления Supabase.
- [ ] Настроить мониторинг ошибок и оповещения.
- [ ] Проверить лимиты и стоимость Supabase на ожидаемую аудиторию.
- [ ] Убедиться, что в клиентском приложении нет service_role/secret ключей.
- [ ] Настроить rate limits и мониторинг злоупотреблений.

## 2. Безопасность пользователей

- [ ] Протестировать блокировку с обеих сторон: поиск, совпадения, личные чаты и групповые приглашения.
- [ ] Проверить отправку жалобы на профиль и встречу.
- [ ] Назначить ответственных за обработку жалоб и определить сроки реакции.
- [ ] Создать защищённую роль модератора и журнал действий модерации.
- [ ] Подготовить процесс эскалации угроз, преследования и сообщений об опасности.
- [ ] Определить правила удаления запрещённого контента и апелляций.
- [ ] Проверить, что скрытие профиля удаляет сохранённую геопозицию.
- [ ] Проверить разрешение геолокации на iOS, Android и Web; убедиться, что фоновые разрешения не запрашиваются.

## 3. Юридические документы и приватность

- [ ] Указать юридическое лицо/оператора приложения, адрес и контакт для обращений.
- [ ] Подготовить и проверить с юристом Политику конфиденциальности (`docs/PRIVACY_POLICY_DRAFT.md` — черновик создан, заполнить реквизиты и подтвердить фактические процессы).
- [ ] Подготовить и проверить Условия использования (`docs/TERMS_OF_USE_DRAFT.md` — черновик создан, необходимы юридические реквизиты и проверка).
- [ ] Опубликовать Правила сообщества и правила безопасности офлайн-встреч.
- [ ] Описать цели обработки, категории данных, сроки хранения и получателей данных.
- [ ] Описать использование Supabase, картографических тайлов и геокодирования третьими сторонами.
- [ ] Реализовать запрос на выгрузку данных и удаление аккаунта.
- [ ] Проверить требования законодательства тех стран, где приложение будет доступно.
- [ ] Подготовить контакт для запросов по персональным данным и процедуру их обработки.

## 4. Публикация приложений

- [ ] Создать/подтвердить аккаунт Google Play Console.
- [ ] Создать/подтвердить Apple Developer account.
- [ ] Подготовить иконку, скриншоты, описание и возрастной рейтинг.
- [ ] Заполнить декларации Data Safety / App Privacy на основании фактического поведения приложения.
- [ ] Проверить deep links, подтверждение email и восстановление пароля; отдельно проверить, что ссылка открывает правильную установленную сборку.
- [ ] Протестировать сборки на физических iOS и Android устройствах.
- [ ] Проверить слабую сеть, отсутствие разрешений, отказ GPS и пустые состояния.
- [ ] Провести закрытое тестирование с небольшой группой пользователей.

## 5. Продуктовые проверки

- [ ] Регистрация и вход после подтверждения email.
- [ ] Создание, редактирование, отмена и поиск встреч.
- [ ] Заявки, приглашения и ограничения вместимости.
- [ ] Взаимные лайки и отмена симпатии.
- [ ] Личные и групповые чаты в реальном времени.
- [ ] Повторный вход и восстановление истории.
- [ ] Фотогалерея, удаление фото и ограничения размера.
- [ ] Геопоиск, радиусы, скрытие профиля и блокировки.
- [ ] Жалобы на профили и встречи.
- [ ] Проверка поведения при ошибках Supabase и потере сети.

## 6. Что не следует объявлять готовым заранее

- Верификация личности и liveness — пока нет выбранного провайдера и проверенного процесса.
- Панель модератора — пока нет защищённых ролей, очереди и регламента.
- Push-уведомления — пока нет настроенного провайдера и проверенных токенов устройств.
- Публичный запуск — пока не закрыты юридические документы, безопасность и тестирование на устройствах.

## 7. Автоматически проверено 19.11.2026

- База Supabase активна; все таблицы схем public и storage имеют включённый RLS.
- Добавлены недостающие индексы для 12 внешних ключей; предупреждение Supabase Advisor об unindexed foreign keys исчезло.
- В 21 RLS-политике auth.uid() обёрнут в scalar SELECT для однократного вычисления на запрос; предупреждение auth_rls_initplan исчезло. Оставшиеся INFO unused_index ожидаемы для пустой/малонагруженной базы — индексы не удалять без реальной статистики трафика.
- Единственная таблица без прямых RLS-политик — user_message_preferences: прямые права для клиентских ролей отозваны, доступ выполняется через проверяемые RPC.
- У публичных функций SECURITY DEFINER нет права выполнения у роли anon.
- Внутренние RLS-helper функции перенесены в закрытую схему private; оставшиеся SECURITY DEFINER RPC доступны только авторизованным сценариям приложения и требуют проверки пользователя/роли.
- Проверен RLS в имитации authenticated-сессии единственного пользователя: собственный профиль читается, таблица настроек личных сообщений напрямую не читается, moderator RPC возвращает true.
- Исправлена изоляция групповых сообщений по конкретной встрече; отправка новых сообщений запрещена после закрытия/отмены встречи.
- RPC-проверки приватности профиля и возможности начать личный чат сверяют инициатора с auth.uid(), а не доверяют переданному клиентом UUID.
- Storage: avatars — публичное чтение, profile-photos — приватное чтение; для обоих бакетов ограничение 5 МБ и MIME JPEG/PNG/WebP.
- Edge Functions delete-account и send-notification развёрнуты и активны с обязательной JWT-проверкой.
- В GitHub Actions на commit `8226fc9a68ce181ab9000ce3ef0d899f73f9b3a3` успешно завершились `npm ci`, `npm audit --audit-level=high`, `expo install --check`, `expo-doctor`, TypeScript и exports Web/Android/iOS. Это проверка JavaScript bundle/export, не замена native EAS build или физического тестирования. Локальный полный прогон Windows отдельно не подтверждён.

## 8. Блокеры перед реальным запуском

- Не подтверждены фактические Redirect URLs в Supabase Auth; нужно проверить ссылки подтверждения почты и восстановления пароля на опубликованном Web URL и на телефонах.
- В Supabase Advisor отмечено, что защита от скомпрометированных паролей (Leaked Password Protection) выключена.
- EAS-проект привязан и подтверждён: owner `marrksss131s-team`, project ID `649dc7e2-142d-4860-b56b-9172c19cfcb9` (также указан в `app.json`). Push всё ещё не готов до проверки реальных токенов устройств и доставки уведомлений.
- Не проведён сценарный тест под двумя независимыми аккаунтами и на физических iOS/Android устройствах.
- Единственный текущий Auth-аккаунт назначен модератором guarded bootstrap-миграцией (она срабатывает только при ровно одном пользователе и пустой таблице ролей). Для полноценного теста двух независимых пользователей всё ещё нужен второй аккаунт.
- Не заполнены юридические сведения оператора, политика конфиденциальности, условия использования и правила сообщества; их нельзя достоверно придумать вместо владельца.
- Возраст 18+ сейчас подтверждается самодекларацией в форме, без проверки документа или даты рождения; если выбранная юрисдикция требует строгую age assurance, до запуска нужен соответствующий процесс/провайдер.
- Не подтверждены резервное копирование, мониторинг, лимиты расходов и регламент работы модерации.

## 9. Автоматически проверено 21.11.2026

- EAS owner/project ID подтверждены чтением локального `app.json` и успешным запросом списка сборок по проекту. В GitHub `main` привязка добавлена коммитом [e363f76](https://github.com/333cloud/posidim/commit/e363f76b1935b257e7d7aaf53e76250e5b87556c).
- Android internal preview APK завершён 20.11.2026 (SDK 57, build ID `90c85449-1e2f-458d-976e-0ca95f3c60ee`); артефакт истекает 04.12.2026. [APK](https://expo.dev/artifacts/eas/fbQubfub4i4yCH8CmNx4JxMXjuR_0f7SkaXaCe9hoow.apk). SHA коммита в метаданных сборки отсутствует; сборка предшествует четырём последним push-фиксам, поэтому актуальный main ещё не подтверждён этой APK.
- iOS simulator build завершён 20.11.2026 (SDK 57, ID `f3c5c99b-0536-4990-b843-ffadcc23b056`); это simulator archive, не IPA для реального устройства/App Store.
- GitHub Actions run #227 для commit `e363f76` завершился success: npm install/audit, Expo dependency check/Doctor, TypeScript и Web/Android/iOS export. [CI](https://github.com/333cloud/posidim/actions/runs/44886116607).
- На Windows `DESKTOP-2IDEH2B` подтверждены Node `v26.13.1`, npm `11.20.0`, `npm run typecheck` (exit 0), `npm audit --audit-level=high` (0 vulnerabilities) и локальные Expo exports Web, Android, iOS (exit 0; результаты в `%LOCALAPPDATA%\Temp\posidim-*-export`).
- `npm run lint` на локальной Windows-папке завершился ошибкой: 54 errors / 49 warnings. В корне присутствуют диагностические скрипты, логи и backup-файлы, которых нет в GitHub main; targeted lint app/lib/scripts также завершился с 43 errors (включая React Compiler/ref правила и Node `__dirname`). CI lint не запускает. Чистый source-only lint не подтверждён; не считать lint зелёным.
- Commit `9e7e69db` добавил CORS preflight (`OPTIONS`) и заголовки для JSON-ответов в исходники `send-notification` и `delete-account`; readback подтвердил все ответы через helper. Production Edge Functions не развёртывались; Deno на Windows не установлен, CI не проверяет Deno-код, поэтому live web preflight/type-check ещё не подтверждены.
- Git отсутствует в PATH на Windows-компьютере; локальный working-tree status не подтверждён. Новые EAS cloud builds в этой проверке не запускались.

## 10. Автоматически проверено 22.11.2026

- Текущий main SHA: `aaca7ce5b7f221c91b9e31a803872ac6fb6e7ae`. Commit `8d13f6b` исправляет ответ Edge Function `delete-account`: отсутствие Authorization теперь возвращает 401 Unauthorized, а ошибка конфигурации остаётся 500. Readback файла и diff подтверждены; CI run #232 завершился success. [CI](https://github.com/333cloud/posidim/actions/runs/45001459285).
- Проверена вместимость приглашений: интерфейс явно сообщает, что вместимость включает организатора, а host не входит в accepted `event_members`. Проверка `v_count + 1 >= capacity` в `respond_to_event_invitation` поэтому оставлена как корректная. Временное изменение в commit `9521d1b` было отменено commit `aaca7ce` до production-развёртывания; оба CI (#233 и #234) прошли. [CI #234](https://github.com/333cloud/posidim/actions/runs/45001630524).
- Expo/EAS read-only: Android preview APK build `90c85449-1e2f-458d-976e-0ca95f3c60ee` и iOS Simulator build `f3c5c99b-0536-4990-b843-ffadcc23b056` — FINISHED. Оба без git commit SHA; EAS metadata указывает SDK 57, тогда как main `package.json` закрепляет Expo `~54.0.0`. Точное соответствие этих build artifacts актуальному main не подтверждено — требуется сверить версии и собрать main заново.
- Компьютер `DESKTOP-2IDEH2B` недоступен (offline, последний контакт примерно 9 часов назад). Локальные проверки typecheck/lint/audit/export сегодня не выполнялись; предыдущие результаты от 21.11 не переутверждены.
- В текущем main `package.json` отсутствует script `lint`; CI не запускает ESLint. CI #234 подтвердил npm install/audit, Expo dependency check, Expo Doctor, TypeScript и Web/Android/iOS export, но не Deno/SQL tests.
- В `app/index.tsx` статический поиск не обнаружил `TODO`, `FIXME` или пустых `onPress/onClick` handlers. В репозитории не найден каталог `assets/`; `app.json` не задаёт custom app icon/splash — магазинные материалы/иконка остаются блокером.
- Static review подтвердил риск Storage abuse: RLS для `profile-photos` ограничивает upload папкой владельца и тип/размер файла, но не количеством объектов. DB trigger ограничивает rows `profile_photos` пятью; прямой upload в Storage может обходить этот metadata limit и создавать orphan files. `delete-account` удаляет только одну страницу Storage list (limit 1000). Нужна безопасная серверная/storage-quota стратегия и проверка удаления; production SQL/Storage не менялся.
- Live Supabase project/Advisor/function status не проверены: доступный Supabase skill в этом запуске отсутствует (skills listing пуст). Edge Function CORS fixes всё ещё не подтверждены deployment в production.

- Telegram OIDC first-time signup is blocked by the current profile trigger: `create_profile_for_new_user` requires `raw_user_meta_data.age`, while the Telegram OIDC `profile` claims documented by Telegram do not include age; app `signInSocial` sends no age metadata. This is a static code-path finding, not a live OAuth test. Do not relax the 18+ check or assign a default age; design an explicit age-confirmation/onboarding flow before enabling new Telegram registrations. [Telegram OIDC claims](https://core.telegram.org/bots/telegram-login).
- Potential block/invitation policy gap: `event_invitations` insert RLS validates host and open event but not `user_blocks`, and the invitation push branch validates invite/event without checking blocks. UI profile visibility filters blocked profiles, but direct API invitations may bypass that filter. Review/define blocking semantics and add server-side enforcement before beta; no production policy/function changes made.


## 11. Автоматически проверено 23.11.2026

- Актуальный GitHub `main`: `798687a0cd4ac276aef30712edee185abe519bc7` (коммит от 22.11; новых коммитов на момент проверки нет). Последний GitHub Actions run #236 для этого SHA завершился `success`: npm install, `npm audit --audit-level=high` (CI log: 0 vulnerabilities), Expo dependency check, Expo Doctor, TypeScript, exports Web/Android/iOS. [CI #236](https://github.com/333cloud/posidim/actions/runs/45001907619). Это не native EAS build и не device QA. В логе есть deprecation предупреждения о Node 20 actions и `punycode`, но run успешен.
- `app.json` readback подтверждает Expo owner `marrksss131s-team` и project ID `649dc7e2-142d-4860-b56b-9172c19cfcb9`. EAS read-only list: Android preview build `90c85449-1e2f-458d-976e-0ca95f3c60ee` и iOS simulator build `f3c5c99b-0536-4990-b843-ffadcc23b056` — FINISHED, SDK 57, commit SHA отсутствует; `package.json` на main указывает Expo `~54.0.0`. Источник этих сборок не подтверждён как текущий main; не считать APK/iOS simulator актуальными builds. EAS workflow list пуст.
- GitHub `package.json` readback: script `lint` и ESLint dependency отсутствуют; CI не запускает ESLint. Отдельный lint не подтверждён/не выполнен на актуальном main.
- Desktop Commander показал `DESKTOP-2IDEH2B` Online (последний контакт 3 минуты на момент запроса), однако remote terminal/read-file вызовы не получили ответа и завершились timeout/pending. Локальный аудит был запущен, но результаты `git status`, `npm run typecheck`, `npm run lint`, `npm audit`, Expo exports, Expo Doctor и поиск placeholders не получены. Не переиспользовать прошлые локальные результаты как сегодняшние; повторить при восстановлении командного канала.
- Supabase live project, Advisors, deployed Edge Functions, Auth settings и Storage policies не проверены: Supabase skill отсутствовал в доступном списке. Production не изменялся.
- Read-only повторный просмотр main подтвердил сохраняющиеся статические риски: Telegram OAuth signup требует age metadata, которой provider не предоставляет; invitation insert policy и invitation push branch не проверяют блокировки в обе стороны; upload в `profile-photos` не enforce-ит лимит объектов, а `delete-account` list удаляет только первую страницу до 1000 объектов. Не выполнялись live tests; production SQL/Storage/Functions не изменялись.


## 12. Автоматически проверено 24.11.2026

- GitHub main остаётся на commit `fc74efc5d83ccfed42ccfa13a059b23c14ce79d1`; последний push-triggered CI run #237 завершён success. Jobs/steps read-back подтверждает успешные install, audit, Expo dependency check, Expo Doctor, TypeScript и exports Web/Android/iOS. [CI #237](https://github.com/333cloud/posidim/actions/runs/45144172365).
- Security-hardening PR #2 остаётся open/draft, не merged. Current head `cf130f18399b32907ab10aec3a35ee62bc836fc6`. В invitation migration branch-only commit добавил SECURITY DEFINER trigger, чтобы проверять reverse blocks, невидимые inviter-side RLS; последний commit также блокирует acceptance pending invitation при блокировке в любую сторону и ограничивает insert только статусом pending и responded_at NULL. Read-back/diff confirmed. CI #240 success относится к предыдущему head `983a13f`, а не current `cf130f`; check run для latest head не обнаружен, поэтому SQL изменения ещё не validated by CI. [CI #240](https://github.com/333cloud/posidim/actions/runs/45360515845). PR description claims production Supabase verification, но live project/DB independently not checked. No merge/deployment.
- Локальный Windows проект в указанной папке доступен. Он **не является Git working tree** (git status/rev-parse сообщают not a git repository), поэтому не может быть доказанным checkout main; hash comparison показывает отличия от GitHub main в `app/index.tsx`, `app/auth/social.tsx`, `package.json`, `app.json`, обе Edge Functions. `lib/supabase.ts` и `eas.json` совпадают по Git blob hash. Local package Expo `~57.0.33`, RN `0.86.3`; GitHub main package Expo `~54.0.0`, RN `0.81.5`. Local folder имеет `assets/icon.png` и `assets/adaptive-icon.png`; main не содержит assets directory и app.json не задаёт icon. Локальные результаты нельзя переносить на main.
- На локальном (SDK57, non-Git) snapshot: `npm run typecheck` exit 0; полный `npm audit` — 0 vulnerabilities; Expo Doctor 21/21 passed; Web, Android, iOS exports завершились exit 0. `npm run lint` exit 0: 0 errors, 9 React hooks dependency warnings в `app/index.tsx` (строки 247, 358–359, 362, 373, 494–496, 628). Source не менялся; exports создали локальный `dist`.
- EAS read-only list подтверждает finished Android SDK57 preview APK builds (`90c85449...`, `aa6151e8...`) и iOS simulator SDK57 (`f3c5c99b...`); также есть старые SDK54 builds. SHA коммита отсутствует во всех, поэтому не подтверждено, что они собраны из актуального main. [Android APK 1](https://expo.dev/artifacts/eas/fbQubfub4i4yCH8CmNx4JxMXjuR_0f7SkaXaCe9hoow.apk) · [Android APK 2](https://expo.dev/artifacts/eas/QI4UmQXE7zHLTadzXtHPPMp9cxpbCuh4lDHY_MTS96g.apk) · [iOS Simulator](https://expo.dev/artifacts/eas/MDi7yoR5YemIPxiGeWQlXFTiA5r-SL07hza3C0meuWI.tar.gz). New EAS builds not started (no approved build usage budget).
- Local static scan found no empty `onPress/onClick/onSubmit` handlers; broad placeholder search matched input placeholder attributes and the intentionally disabled VK “soon” UI, not an obvious TODO/FIXME.
- Supabase production live status/Advisors/Auth/Storage/Edge deployments not checked: Supabase skill unavailable in this run. No production schema, Auth, Storage, secrets, or Edge deployments changed.
- CI #241 для commit `98b706c4` (предыдущая проверка чек-листа) завершился success: все install/audit/Expo/TypeScript и Web/Android/iOS export steps прошли. [CI #241](https://github.com/333cloud/posidim/actions/runs/45361126499).
- Дополнительная статическая проверка локального SDK57 snapshot: age-confirm checkbox и post-OAuth Telegram signup draft не устраняют блокировку создания профиля. `supabase/schema.sql` по-прежнему объявляет `profiles.age NOT NULL`, а `create_profile_for_new_user()` требует `raw_user_meta_data.age` до OAuth callback; age-discoverability migration в PR не меняет этот trigger. Первичная Telegram регистрация остаётся неподтверждённо/вероятно заблокированной. Не изменять schema/trigger без разрешения владельца и тестового сценария.
- CI #242 for checklist commit `f6c402e0` завершился success: все workflow steps completed. [CI #242](https://github.com/333cloud/posidim/actions/runs/45361578061).


## 13. Автоматически проверено 25.11.2026

- GitHub main read-back: актуальный SHA `71c9390565db83b023e27b47e1b67a42572c4a0b` (commit 24.11.2026). Новых push на main сегодня не обнаружено. Последний main CI #243 завершился `success`; предыдущие #242 и #241 также success. [CI #243](https://github.com/333cloud/posidim/actions/runs/45361961067).
- Security-hardening PR #2 остаётся open/draft, не merged, GitHub API на момент проверки указывает `mergeable=false`. Current head `cf130f18399b32907ab10aec3a35ee62bc836fc6`; CI #240 success относится к предыдущему head `983a13f`, для текущего head подтверждённого CI не найдено. PR migrations/functions reviewed read-only; production Supabase deployment/status в этом запуске не подтверждены. [PR #2](https://github.com/333cloud/posidim/pull/2) · [CI #240](https://github.com/333cloud/posidim/actions/runs/45360515845).
- Windows `DESKTOP-2IDEH2B` онлайн. Local project `C:\Users\Yurkos\Desktop\posidim\posidim-main` не является Git working tree; local version Expo SDK 57 / RN 0.86.3 отличается от GitHub main Expo SDK 54 / RN 0.81.5. Local checks apply only to this separate snapshot, not main.
- Local snapshot: `npm run typecheck` exit 0; `npm audit --audit-level=high` found 0 vulnerabilities; `npm run lint` exit 0 with 0 errors and 9 React Hook dependency warnings. Local `package.json` has lint script, but main GitHub package lacks it; CI main does not run ESLint.
- Local Expo Doctor: 15/21 checks passed, exit 1. Failures include Expo API network reset (`ECONNRESET`), npm dependency-tree explain calls returning code 134, Expo install check process crash (3221226505), and npm version detection warning despite npm 11.20.0 reported locally. Treat Doctor as unresolved/failed, not a green result.
- Local Expo exports: Web PASS (exit 0, bundle 1.8 MB), Android PASS (exit 0, Hermes bundle 3.8 MB), iOS PASS (exit 0, Hermes bundle 3.5 MB). Exports are from the non-Git SDK57 snapshot, not current GitHub main.
- Local source scan of app/lib/scripts: 7 source files; no TODO/FIXME/NotImplemented or empty onPress/onClick/onSubmit handlers found. Routes present: auth callback, confirmation, social callback, main screen, privacy, layout. Local assets `icon.png` and `adaptive-icon.png` exist. These assets are not present in current main.
- EAS list read-only: finished Android preview builds SDK57 (IDs `90c85449-1e2f-458d-976e-0ca95f3c60ee`, `aa6151e8-27fa-4b7e-bdf8-bc63807f0123`) and iOS simulator SDK57 (ID `f3c5c99b-0536-4990-b843-ffadcc23b056`); older SDK54 Android/iOS builds also listed. All build metadata lacks git SHA. No new EAS build was started. Existing artifacts cannot be confirmed as builds of current main; iOS simulator archive is not an installable IPA/App Store build.
- Supabase live status/Advisors/Auth settings/Storage policies/deployed Edge Function versions not checked: Supabase skill was not present in the available skills listing, so connector actions were not invoked without required instructions. Production was not changed.
- No source-code change was made to GitHub main during this audit; checklist-only report records verified findings and limitations.


## 14. Автоматически проверено 26.11.2026

- GitHub main remains at commit `50892e1989b4c73368608af894c2d59524cb60a`; no newer commits were found. CI run #244 is completed successfully. Job read-back confirms install, audit, Expo SDK dependency check, Expo Doctor, TypeScript, and Web/Android/iOS exports all passed. [CI #244](https://github.com/333cloud/posidim/actions/runs/45579923764).
- Local Windows project `C:\\Users\\Yurkos\\Desktop\\posidim\\posidim-main` is reachable and online, but is not a Git checkout (`.git` absent); it is a separate SDK57 snapshot, while GitHub main is SDK54. Local results must not be attributed to main.
- Local `npm run typecheck` passed (exit 0); `npm run lint` passed (exit 0, 0 errors and 9 React Hook dependency warnings); full `npm audit` found 0 vulnerabilities. Local exports passed: Web (1.8 MB bundle), Android (3.8 MB Hermes), iOS (3.5 MB Hermes), each exit 0 and written to separate Temp folders. These exports are from the local SDK57 snapshot, not GitHub main.
- Local Expo Doctor failed: 20/21 checks passed; only package version check failed, expecting Expo `~57.0.34` but found `57.0.33`. No dependency update was applied. An initial audit wrapper failed because its log directory was absent and was stopped; the typecheck/lint/audit checks above were rerun individually and their exit codes confirmed.
- Local static scan: 7 source files in app/lib/scripts; no TODO/FIXME/NotImplemented or empty onPress/onClick/onSubmit handlers found. Six app routes were present (auth callback, email confirm, social callback, main screen, privacy, layout); local `icon.png` and `adaptive-icon.png` exist. Main GitHub package does not contain an ESLint script/dependency, so lint is not part of CI.
- EAS project ID/owner are present in local `app.json` and GitHub main. Read-only EAS list confirmed two finished Android SDK57 preview APKs and one finished iOS simulator build, all created 20.11.2026, without Git SHA. Artifacts expire 04.12.2026. No new EAS builds were started; simulator archive is not an IPA/device build.
- Draft security-hardening PR #2 remains open and unmerged, head `2b55bc95c931aa207c6ed558f72c7253399e31dc`, base `fc74efc5d83ccfed42ccfa13a059b23c14ce79d1`; GitHub reports `mergeable=false`/`dirty`, head commit status pending with zero statuses and zero check-runs. Do not merge or treat the PR's production-Supabase assertions as live-verified by this audit. PR contains production SQL migrations and Edge Function changes; no production changes were made.
- Supabase live project, Advisors, deployed functions, Auth configuration, and Storage policies were not checked because the Supabase skill was not present in the available skill list; connector actions were not invoked without required instructions. No production Supabase changes were made.
- No application source changes were made today; this section records verified statuses only.

## 8. Verified automated audit — 2026-11-27

- Main commit `c63f743b2fc64c8c32e9fc4b033b653cd572c1f0`: hardens event invitations, push block checks, and account Storage cleanup. GitHub CI run #247 completed successfully for this commit.
- `supabase/event_invitations.sql` now requires pending-only inserts, null `responded_at`, host ownership of an open event, and a database trigger checking blocks in both directions for insert and pending-to-accepted updates. A separate migration `supabase/migrations/20261127104356_blocked_event_invitation_guards.sql` was added for existing databases. **Not deployed to production.**
- `send-notification` now fails closed if block checks error and suppresses direct-message, like, invitation, group-message, and cancellation notifications when either user has blocked the other. **Not deployed to production.**
- `delete-account` now recursively paginates Storage listings, collects both photo/avatar paths before removal, removes in batches of 100, and aborts safely at a 10,000-entry cap or on listing/removal errors before deleting the Auth user. **Not deployed to production.**
- Local checks on the available Windows SDK 57 snapshot: `npm run typecheck` PASS; `npm run lint` PASS (9 React Hooks warnings); `npm audit --audit-level=high` reports 0 vulnerabilities; Web/Android/iOS exports PASS. Expo Doctor 20/21: only mismatch `expo ~57.0.34` expected, `57.0.33` found. The local folder is not a Git checkout and is not the GitHub main SDK 54 source.
- Temporary local Deno type-check of the two changed Edge Functions PASS. Temporary PGlite checks PASS for invitation baseline/migration (unblocked invite, direct accepted insert rejected, reverse-block invite rejected, reverse-block acceptance rejected, pending remains). Temporary mock check PASS for recursive Storage pagination/batched removal and 10,000-entry fail-safe. These tests are not committed and are not in GitHub CI.
- EAS recent builds are finished but have no source SHA; SDK 57 Android APKs and iOS Simulator archive are not confirmed as builds of current main. No new cloud builds were started.
- GitHub main has no tracked `assets/` directory and `app.json` has no app icon/splash declaration. Store-ready artwork is still missing.
- Supabase live state (Auth, RLS, deployed Edge Functions, Advisors, leaked-password protection) was not inspected in this run because the required Supabase skill/tool instructions are unavailable. No production changes were made.

Outstanding items still visible in Draft Security PR #2 but not on main include push rate limiting, Storage-level photo count enforcement, and database discoverability age guard; PR #2 remains draft and dirty/unmergeable. Telegram OAuth signup age/onboarding, native device testing, safety/moderation workflow, legal review, store accounts and assets remain launch blockers.



## 15. Автоматически проверено 28.11.2026

- GitHub main is commit `421531b8aa9e56d40a846ba4b07054ad890fd555` (last commit 27.11.2026). GitHub Actions run #248, run ID `45970820471`, completed `success`; read-back of all job steps confirms dependency install, audit, Expo SDK dependency check, Expo Doctor, TypeScript, and Web/Android/iOS exports all passed. [CI #248](https://github.com/333cloud/posidim/actions/runs/45970820471). GitHub commit combined status returned no separate status entries; the Actions run itself is confirmed successful.
- Main `.github/workflows/ci.yml` does not run ESLint; main `package.json` has no `lint` script or ESLint dependency. Local lint is not part of CI.
- Desktop Commander device `DESKTOP-2IDEH2B` is Offline (last seen 18 hours ago). No local Windows commands were run today; local typecheck, lint, npm audit, exports, static scan, and native build checks are **not performed** in this audit.
- EAS read-only build list: latest 5 listed builds all FINISHED; two Android preview APKs and one iOS simulator archive use SDK 57 and were created 20.11.2026; older SDK54 builds are also present. All listed builds have no Git SHA. Artifacts expire 04.12.2026. EAS workflow list is empty; no active build was found in the returned list. These are not verified builds of current main (Expo SDK54).
- Supabase live project `romsqawhikabdtwsrxkb` is `ACTIVE_HEALTHY`. Read-only migration history has 12 entries and latest applied version `20261123090815_service_role_only_policy_for_push_limits` (23.11.2026). Main has newer migration `20261127104356_blocked_event_invitation_guards.sql`, not present in the production migration history. **No production writes were made.**
- Live `event_invitations` trigger catalog contains only `event_invitations_rate_limit`; `reject_blocked_event_invitation()` does not exist and both block-enforcement triggers are absent. Production `respond_to_event_invitation()` is SECURITY DEFINER and its body does not re-check mutual blocks. The insert policy checks block rows, but inviter-side RLS may hide reverse-block rows. This creates a verified code/catalog risk: a reverse-blocked invite can bypass the policy's subquery and a pending invitation can be accepted after a block. The main migration/script adds a SECURITY DEFINER trigger for insert and pending-to-accepted update; it is **not deployed**. Live behavior was not tested with two real accounts.
- Live Edge Functions are ACTIVE with JWT verification: `send-notification` version 8 (updated 23.11) and `delete-account` version 6 (updated 23.11). Live `send-notification` uses `consume_push_notification_budget` and rejects over 60 requests per 60-second window, with mutual-block checks. Main `send-notification` source requires a specific `messageId` for direct/group message notifications but has no rate-limit RPC call. The live function has rate limiting but no `messageId` requirement. This is deployment/source drift; deploying main as-is could remove the live rate limit.
- Live `delete-account` v6 deletes folder contents recursively as it goes, with a 10,000-entry cap reset per folder and removals before all subfolders have been enumerated. Main source collects owned file paths before removing them and shares a 10,000-entry counter across recursion. Production is behind main; deletion was not tested and the function was not deployed.
- Supabase Security Advisor reports 16 SECURITY DEFINER functions executable by authenticated users (generic exposure warning, not 16 confirmed vulnerabilities). Key functions read: `get_moderation_queue` and `review_report` check moderator role; `find_nearby_profiles` requires authentication, bounds radius to 1–40 km, filters discoverable profiles and mutual blocks; direct conversation/profile helpers enforce auth ownership and block checks. Full review of all 16 RPCs remains pending.
- Supabase Auth Advisor confirms Leaked Password Protection is **disabled**. Health Advisor returned no lints. Performance Advisor has 16 INFO unused-index findings; no index was removed.
- Draft PR #2 remains open/draft and unmerged, head `2b55bc95c931aa207c6ed558f72c7253399e31dc`, base `fc74efc5d83ccfed42ccfa13a059b23c14ce79d1`; comparison to current main is diverged (12 commits ahead, 8 behind). PR head has 0 check-runs and no PR workflow runs returned. Some 23.11 migrations in this branch are recorded in production migration history, while source/PR/main remain divergent; reconcile before deployment.
- No application code was changed today. This section records verified live/project statuses and confirmed drift only.



## 16. Автоматически проверено 29.11.2026

- GitHub `main` подтверждён как `ae6ad217b47dcac00121b27b0099c00e89daa94e`. Исправлены два callback-экрана: `app/auth/callback.tsx` и `app/auth/confirm.tsx` теперь читают `error_description` с fallback на OAuth `error`, чтобы ошибка провайдера не терялась, когда description отсутствует. Read-back обеих файлов подтвердил замену. CI #250 для commit `696fbe4387c7cf23429d0781521a49a25a70eb7b` и CI #251 для `ae6ad217b47dcac00121b27b0099c00e89daa94e` завершились success; read-back steps подтверждает install, audit, Expo checks, TypeScript и exports Web/Android/iOS. [CI #250](https://github.com/333cloud/posidim/actions/runs/46241329863) · [CI #251](https://github.com/333cloud/posidim/actions/runs/46241475640).
- GitHub API read-only: branch `main` не protected; required status checks выключены/пусты. Это release-process risk; branch protection/settings не менялись.
- Production Supabase `romsqawhikabdtwsrxkb` ACTIVE_HEALTHY. 12 migrations; latest `20261123090815_service_role_only_policy_for_push_limits`. Все 17 public tables имеют RLS enabled. Edge Functions ACTIVE, JWT verification true: `send-notification` v8, `delete-account` v6.
- Production `event_invitations` trigger catalog содержит только `event_invitations_rate_limit`; `reject_blocked_event_invitation` и block-guard insert/acceptance triggers отсутствуют. Live `respond_to_event_invitation()` SECURITY DEFINER не содержит mutual-block recheck. Production history включает версию `20261123090435_enforce_blocks_on_event_invitations`, но main migration `20261127104356_blocked_event_invitation_guards.sql` отсутствует в production history. Код migration на main проверен; live behavior с двумя аккаунтами не тестировался. Production schema не менялась.
- Production Storage trigger `enforce_profile_photo_object_limit` read-back подтверждает ограничение bucket `profile-photos` максимум 5 объектов на user folder. Это live trigger; real upload scenario не запускался.
- Production `send-notification` v8 вызывает service-role-only `consume_push_notification_budget` (max 60 per 60 seconds; grant service_role=true, authenticated/anon=false). GitHub main Edge Function не вызывает этот RPC, а все main SQL files/migrations не содержат rate-limit table/function/migration. Main Function additionally requires a specific `messageId` for direct/group messages; live function has no such requirement. Deployment/source drift confirmed; do not deploy main notification function until rate limit is ported and tested. No production deployment.
- Production `delete-account` v6 resets its 10,000-entry counter per recursive folder and deletes batches while traversing. Main version collects paths first and shares the counter across recursion. Production is behind main; deletion was not tested.
- Security Advisor: 16 SECURITY DEFINER functions executable by `authenticated` (generic warning; anon EXECUTE denied in the queried list). Leaked Password Protection is OFF. Health Advisor has no lints. Performance Advisor has 16 INFO unused indexes; none removed.
- Draft PR #2 remains open/draft/unmerged, GitHub currently reports `mergeable=false`, 12 commits ahead / 8 behind; head has no check-runs. PR contains the missing push-budget migration and related hardening, but it is not safe to merge wholesale without reconciling base, production migration history, and live functions.
- Expo/EAS read-only: 5 recent builds returned, all FINISHED; latest SDK57 Android preview APKs and iOS Simulator archive have no Git SHA. Main uses Expo SDK54. No active build or EAS workflow was returned. Existing artifacts expire 04.12.2026; no new builds started.
- Desktop Commander `DESKTOP-2IDEH2B` is Offline (last seen 41 hours ago). No local checks were run today.
- Static code review: Telegram OAuth sends no age metadata; main profile schema requires age and auth-user trigger rejects missing age. First-time Telegram signup remains blocked until explicit age-confirmation onboarding is designed. No OAuth provider test performed.
- No production Supabase changes, Auth settings changes, secret changes, native EAS builds, or app-store actions were performed in this audit.

## 17. Автоматически проверено 30.11.2026

- На начало аудита GitHub `main` был commit `de404b4ea1431ec4796ded0dff37db1aaa4b0f1d`; run #252 (ID `46241666072`) завершился `success`, все steps PASS. [CI #252](https://github.com/333cloud/posidim/actions/runs/46241666072). Run #251 и #250 также success. В ходе аудита добавлен минимальный обработчик ошибки удаления геолокации; текущий main теперь commit `004d6d0ed13aaa03a9db0d71710b633c599056e9`, его CI #254 (ID `46388159352`) завершился `success`, read-back всех steps подтвердил PASS. [CI #254](https://github.com/333cloud/posidim/actions/runs/46388159352).
- GitHub API branch object для `main` возвращает `protected=false`. Запрос полного branch-protection endpoint завершился 403 `Resource not accessible by integration`; подробные settings/required checks не удалось прочитать. Main не защищён branch protection.
- Production Supabase `romsqawhikabdtwsrxkb` ACTIVE_HEALTHY. Read-only SQL подтверждает 17 public tables и RLS на всех 17. Production migration history содержит 12 migrations; последняя `20261123090815_service_role_only_policy_for_push_limits`.
- Live `event_invitations` trigger catalog содержит только `event_invitations_rate_limit`; `reject_blocked_event_invitation()` отсутствует. Live SECURITY DEFINER `respond_to_event_invitation()` не делает mutual-block recheck. Main migration `20261127104356_blocked_event_invitation_guards.sql` существует, но не applied в production. Двухаккаунтный live test не выполнялся.
- Live Edge Functions ACTIVE, JWT verification enabled: `send-notification` v8, `delete-account` v6. Production `send-notification` вызывает `consume_push_notification_budget`; live function RPC grants read-back: EXECUTE только `service_role` (anon/authenticated=false). Main Edge Function не вызывает rate-limit RPC, main migrations не содержат rate-limit table/function; main требует `messageId` для message notifications, live function нет. Source/deployment drift confirmed; не деплоить main notification function без сохранения обеих protections.
- Live `delete-account` v6 удаляет файлы по мере рекурсивного обхода; 10,000-entry counter сбрасывается в каждом folder call. Main собирает файлы до удаления и использует общий counter. Production function не обновлялась; удаление аккаунта не тестировалось.
- Storage trigger catalog включает `enforce_profile_photo_object_limit`, `protect_objects_delete`, `update_objects_updated_at`; сегодня проверено наличие trigger names, не повторялось функциональное upload-тестирование.
- Supabase Advisors: Security — 16 WARN authenticated SECURITY DEFINER functions, 0 anon EXECUTE среди проверенного списка; Leaked Password Protection OFF. Performance — 16 INFO unused indexes. Health — 0 findings. 16 RPC не являются 16 подтверждёнными уязвимостями; полный ручной review остаётся незавершён.
- Static review main: `app/auth/social.tsx` не передаёт возраст в OAuth metadata; `profiles.age` NOT NULL и `create_profile_for_new_user()` требует валидный возраст 18–120. Telegram first-signup onboarding остаётся блокером; реальный OAuth provider не тестировался. Read-back `app.json`/`eas.json`: project ID/owner есть; preview Android profile настроен на APK, production Android — app-bundle, iOS Simulator profile — simulator archive.
- EAS read-only: 5 returned builds FINISHED (3 SDK57: 2 Android preview APK + 1 iOS Simulator; 2 SDK54 older builds), у всех отсутствует Git SHA. Artifacts expire 03–04.12.2026; EAS workflow list пуст. Ни один build не подтверждён как собранный из current main; новых сборок не запускали.
- Desktop Commander `DESKTOP-2IDEH2B` Offline, last seen 66h ago. Локальные Windows typecheck, lint, npm audit, Expo exports/Doctor, static scan и native build status сегодня не выполнены.
- Code commit `004d6d0ed13aaa03a9db0d71710b633c599056e9` в `app/index.tsx`: при ошибке удаления координат после скрытия профиля теперь показывается явное предупреждение, nearby cache очищается; state геолокации не сбрасывается, чтобы не скрывать факт сохранённых координат. Read-back и diff подтвердили точечное изменение. CI #254 PASS, но behavioral/network test на устройстве не выполнен из-за offline DESKTOP. Сегодня application source изменён только этим fix; production DB/Auth/Storage/Edge deployments, secrets, billing, EAS builds и store actions не изменялись.


## 18. Автоматически проверено 17.12.2026

- GitHub `main` read-only подтверждён как `92b3f0be2ff480f19e7a8af9cc8d86b0b9d06156` (последний commit 01.12.2026 08:29:12 UTC; последние 5 коммитов получены). Последний Actions run #256, ID `46607382165`, завершён `failure`; #255 (30.11) — последний success. Job `validate`: checkout, Node setup и install PASS; Dependency security audit FAIL; Expo SDK dependency check, Expo health, TypeScript, exports Web/Android/iOS SKIPPED. В workflow runs последние 10 запусков: #256 failure, #255–#247 success. [CI #256](https://github.com/333cloud/posidim/actions/runs/46607382165).
- GitHub main `package.json` read-back: Expo `~54.0.0`, React Native `0.81.5`; scripts содержат `typecheck`, но отдельного `lint` script нет. Security failure в CI остаётся на npm audit; из предыдущего CI log подтверждён GHSA-ghv9-86vm-4v8m для cross-spawn 7.0.0–7.0.6. Зависимости не менялись.
- Production Supabase `romsqawhikabdtwsrxkb` отвечает `ACTIVE_HEALTHY`, PostgreSQL 17.12. Read-only migration history: 12 записей, latest `20261123090815`; `20261123090435_enforce_blocks_on_event_invitations` применена, `20261127104356_blocked_event_invitation_guards` отсутствует в production history. Read-only trigger catalog: на `event_invitations` присутствует только `event_invitations_rate_limit`; два дополнительных block-guard triggers отсутствуют. На messages/reports/profiles присутствуют rate-limit/adult-discoverability/location-cleanup triggers из вывода catalog. Production schema не менялась.
- Supabase Security Advisor, observed 17.12.2026 08:12 UTC: 16 WARN для SECURITY DEFINER функций, доступных authenticated (общее предупреждение, не 16 доказанных уязвимостей); один WARN `auth_leaked_password_protection` — выключено. Performance Advisor: 16 INFO unused-index findings; Health Advisor: 0 lints. Индексы и Auth settings не менялись. [SECURITY DEFINER guidance](https://supabase.com/docs/guides/database/database-linter?lint=0029_authenticated_security_definer_function_executable) · [Leaked password protection](https://supabase.com/docs/guides/auth/password-security#password-strength-and-leaked-password-protection).
- EAS project `649dc7e2-142d-4860-b56b-9172c19cfcb9`: последние 5 возвращённых builds FINISHED (SDK57: 2 Android preview APK и 1 iOS Simulator; SDK54: 1 Android preview APK и 1 iOS Simulator). У всех отсутствует Git commit SHA; artifacts expired 03–04.12.2026. Ни одна сборка не подтверждена как current main. Новые builds не запускались.
- Desktop Commander `DESKTOP-2IDEH2B` Offline, last seen 66h ago. Все локальные проверки (typecheck, lint, npm audit, Expo export, TODO/placeholders/assets, app/eas config, IPA signing) сегодня не выполнены.
- Production Supabase, Auth settings, secrets, billing, application code и EAS builds не изменялись. Launch blockers остаются: critical dependency/failed CI, missing production invitation block-guard triggers, leaked-password protection OFF, Telegram live test, актуальные native builds/device tests, legal/privacy review, moderation workflow, push device tests и store readiness.
