# Run evidence

- Tool: Codex, локальный terminal runner
- Command: `npx.cmd playwright test tests/add-car.spec.ts --project=chromium`
- Timestamp: `2026-11-26T19:14:49+02:00` (время перед запуском, Europe/Kiev)
- Environment: Windows win32 x64, Node v22.12.0, Playwright 1.62.1, Chromium, https://qauto.forstudy.space
- Actual: `1 failed`; exit code: `1`; passed: 0, failed: 1, skipped: 0.
- FACT — blocker: `page.goto: net::ERR_NETWORK_ACCESS_DENIED at https://qauto.forstudy.space/`, tests/add-car.spec.ts:4:14. Первопричина отказа сетевого доступа не подтверждена.
- Одна команда runner; две попытки одного теста из-за существующего `retries: 1`. Обе завершились ошибкой навигации до гостевого входа и assertions.

| Элемент | Джерело |
|---|---|
| setup | Фактический preflight: Node v22.12.0; Platform win32 x64; CLI Version 1.62.1; CLI Chromium ready: true; CLI config ready: true; Course project structure: OK |
| locator/action | CLI accessibility snapshots и generate-locator: Guest log in e30, Add car e122, Brand e149, Model e152, Mileage e156, Add e161, Audi TT e183 |
| assertions | specs/add-car.md и согласованное задание: URL Garage и видимость Audi TT; specs/guest-garage.md: /panel/garage |

- FACTS:
  - CLI inspection: приложение доступно, Guest log in привёл на /panel/garage.
  - Начальный Garage пуст: You don’t have any cars in your garage; Audi TT отсутствовал.
  - В форме явно выбраны Audi и TT, введено 12000; Add стал доступен.
  - После Add snapshot содержит Audi TT, пробег 12000 и Car added; URL /panel/garage.
  - CLI подтвердил закрытие: Browser 'default' closed.
  - Snapshots: .playwright-cli/page-2026-11-26T17-00-34-775Z.yml; page-2026-11-26T17-02-29-238Z.yml; page-2026-11-26T17-03-40-954Z.yml; page-2026-11-26T17-09-40-480Z.yml.
  - Этот Playwright Test запуск не подтвердил функциональный результат: ошибка возникла при первой навигации.
  - Runner создал screenshot, error-context и trace для обеих попыток; пути указаны в terminal output ниже. Их содержимое в рамках этого запуска не исследовалось.
  - Код теста, config, dependencies, baseline и product code не изменялись на этапе запуска.
- ASSUMPTIONS:
  - ASSUMPTION: ограничение sandbox — предполагаемая причина ERR_NETWORK_ACCESS_DENIED, не подтверждённая диагностикой. Дополнительный запуск вне sandbox был запрошен и отклонён пользователем; он не выполнялся.
- RISKS:
  - PowerShell блокирует npm.ps1 и npx.ps1; использованы стандартные npm.cmd и npx.cmd без изменения execution policy.
  - CLI ранее потребовал разрешения вне sandbox из-за EPERM при создании служебного daemon-каталога в AppData. Из sandbox открытая сессия была недоступна.
  - Попытка CLI run-code завершилась ошибкой разбора аргументов без выполнения кода; отдельные команды CLI успешно выполнили сценарий.
  - Отсутствует cases/qauto/requirements/add-car.md. Правила валидации и дополнительные expected results не выводились.
  - Пустой Garage подтверждён только для исследованной CLI-сессии.
  - Ошибка запуска не объявляется дефектом продукта.
- HUMAN CORRECTION:
  - Пользователь подтвердил отсутствие дополнительного источника в оригинальном starter-архиве и разрешил использовать specs/add-car.md и условие задания.
  - Получены APPROVE SPEC, APPROVE CLI INSPECTION и APPROVE RUN.
  - Дополнительный запуск вне sandbox отклонён.
- DECISION: `STOP` — явное решение пользователя. Зафиксирован результат первого запуска с автоматическим retry; дополнительные запуски не разрешены. Работа остановлена.

## Дословный terminal output

```text

Running 1 test using 1 worker

  x  1 [chromium] › tests\add-car.spec.ts:3:5 › guest can add Audi TT to Garage (324ms)
  x  2 [chromium] › tests\add-car.spec.ts:3:5 › guest can add Audi TT to Garage (retry #1) (240ms)


  1) [chromium] › tests\add-car.spec.ts:3:5 › guest can add Audi TT to Garage ──────────────────────

    Error: page.goto: net::ERR_NETWORK_ACCESS_DENIED at https://qauto.forstudy.space/
    Call log:
      - navigating to "https://qauto.forstudy.space/", waiting until "load"


      2 |
      3 | test('guest can add Audi TT to Garage', async ({ page }) => {
    > 4 |   await page.goto('/');
        |              ^
      5 |   await page.getByRole('button', { name: 'Guest log in', exact: true }).click();
      6 |   await page.getByRole('button', { name: 'Add car', exact: true }).click();
      7 |   await page.getByLabel('Brand', { exact: true }).selectOption({ label: 'Audi' });
        at C:\Users\Karambollka\Desktop\ИИ курсы\qauto-playwright-starter\playwright-starter\tests\add-car.spec.ts:4:14

    attachment #1: screenshot (image/png) ──────────────────────────────────────────────────────────
    test-results\add-car-guest-can-add-Audi-TT-to-Garage-chromium\test-failed-1.png
    ────────────────────────────────────────────────────────────────────────────────────────────────

    Error Context: test-results\add-car-guest-can-add-Audi-TT-to-Garage-chromium\error-context.md

    attachment #3: trace (application/zip) ─────────────────────────────────────────────────────────
    test-results\add-car-guest-can-add-Audi-TT-to-Garage-chromium\trace.zip
    Usage:

        npx playwright show-trace test-results\add-car-guest-can-add-Audi-TT-to-Garage-chromium\trace.zip

    ────────────────────────────────────────────────────────────────────────────────────────────────

    Retry #1 ───────────────────────────────────────────────────────────────────────────────────────

    Error: page.goto: net::ERR_NETWORK_ACCESS_DENIED at https://qauto.forstudy.space/
    Call log:
      - navigating to "https://qauto.forstudy.space/", waiting until "load"


      2 |
      3 | test('guest can add Audi TT to Garage', async ({ page }) => {
    > 4 |   await page.goto('/');
        |              ^
      5 |   await page.getByRole('button', { name: 'Guest log in', exact: true }).click();
      6 |   await page.getByRole('button', { name: 'Add car', exact: true }).click();
      7 |   await page.getByLabel('Brand', { exact: true }).selectOption({ label: 'Audi' });
        at C:\Users\Karambollka\Desktop\ИИ курсы\qauto-playwright-starter\playwright-starter\tests\add-car.spec.ts:4:14

    attachment #1: screenshot (image/png) ──────────────────────────────────────────────────────────
    test-results\add-car-guest-can-add-Audi-TT-to-Garage-chromium-retry1\test-failed-1.png
    ────────────────────────────────────────────────────────────────────────────────────────────────

    Error Context: test-results\add-car-guest-can-add-Audi-TT-to-Garage-chromium-retry1\error-context.md

    attachment #3: trace (application/zip) ─────────────────────────────────────────────────────────
    test-results\add-car-guest-can-add-Audi-TT-to-Garage-chromium-retry1\trace.zip
    Usage:

        npx playwright show-trace test-results\add-car-guest-can-add-Audi-TT-to-Garage-chromium-retry1\trace.zip

    ────────────────────────────────────────────────────────────────────────────────────────────────

  1 failed
    [chromium] › tests\add-car.spec.ts:3:5 › guest can add Audi TT to Garage ───────────────────────
```

