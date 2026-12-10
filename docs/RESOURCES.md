# Ресурсы проекта — анализ (10.12.2026)

Что понадобится для трёх частей проекта (слайды, реферат, симуляция), что уже есть, что поставить и зачем.

> **Статус на 10.12.2026 (компьютер координатора):** установлены uv 0.13.14, Python 3.12.16 (окружение `%USERPROFILE%\.venvs\nuclear-materials`), Typst 0.15.1, LibreOffice 26.8.3, пакеты из `requirements.txt`. Подключены MCP `arxiv` (`.mcp.json`) и 10 навыков K-Dense (`.claude/skills/`).
> Не установлены: шрифты GHEA (вручную), `paper-search-mcp` и Zotero MCP (по желанию), Materials Project MCP (только если симуляция будет про дифракцию).
> Таблица ниже описывает исходное состояние, до установки.

---

## 1. Что уже есть

### На компьютере
| Компонент | Статус | Комментарий |
|---|---|---|
| Python 3.14 (через `py`) | ✅ установлен, но **только pip**, научных пакетов нет | `python` в PATH — заглушка Microsoft Store. Запускать через `py -3.14` или `uv run` |
| Python 3.10 | ❌ сломан (launcher не может его запустить) | игнорировать |
| Git, GitHub CLI (`gh`) | ✅ | для совместной работы команды |
| Microsoft Word 2013 | ✅ | запасной путь DOCX → PDF |
| PowerPoint | ❌ | .pptx создаём кодом (python-pptx); для просмотра/проверки нужен LibreOffice |
| LibreOffice, LaTeX, Pandoc, Node.js, WSL | ❌ | см. раздел 2 |
| Microsoft Edge | ✅ | можно печатать HTML → PDF |
| winget | ✅ | всё ниже ставится одной командой |
| Шрифты с армянскими глифами | ✅ Sylfaen, DejaVu Sans/Serif, Segoe UI | ❌ нет GHEA Grapalat / GHEA Mariam (официальные шрифты РА) |

### В Claude (уже подключено)
| Ресурс | Для чего в проекте |
|---|---|
| Skill `pptx` | генерация и правка презентации (python-pptx) |
| Skill `pdf` | проверка/сборка PDF, извлечение текста из статей |
| Skill `docx` | запасной путь для реферата через Word |
| Skill `dataviz` | единый стиль графиков симуляции и рисунков реферата |
| Skill `deep-research` | большие обзоры литературы по методу (с параллельными субагентами) |
| Web Search + встроенный браузер | поиск статей, сайты лабораторий Армении |
| Google Drive (коннектор) | выкладывать готовые версии для команды |
| Artifacts | интерактивное веб-демо симуляции для защиты (опционально) |

---

## 2. Что установить — базовый минимум

| # | Что | Зачем | Команда |
|---|---|---|---|
| 1 | **uv** | менеджер Python-версий и окружений + `uvx` для MCP-серверов | `winget install --id astral-sh.uv -e` |
| 2 | **Python 3.12** (через uv) | часть физических пакетов (например geant4-pybind) отстаёт от новых версий Python; 3.12 — самый безопасный выбор | `uv python install 3.12` |
| 3 | **Typst** | сборка реферата в PDF (см. раздел 3) | `winget install --id Typst.Typst -e` |
| 4 | **LibreOffice** | рендер .pptx → PDF/PNG для визуальной проверки слайдов (без PowerPoint иначе не увидеть результат) | `winget install --id TheDocumentFoundation.LibreOffice -e` |
| 5 | **GHEA Grapalat / GHEA Mariam** | официальные шрифты РА, стандарт для армянских документов | вручную, напр. [fonter.am](https://fonter.am/en/fonts/ghea-grapalat) |
| 6 | Python-пакеты (база) | расчёты, графики, фитинг, слайды | `uv venv "$env:USERPROFILE\.venvs\nuclear-materials" --python 3.12`, затем `uv pip install -r requirements.txt --python "$env:USERPROFILE\.venvs\nuclear-materials\Scripts\python.exe"` |

> ⚠️ **OneDrive.** Проект лежит в OneDrive. Виртуальное окружение (тысячи файлов) **нельзя** держать внутри — синхронизация будет тормозить и ломать его.
> Решение: переменная `UV_PROJECT_ENVIRONMENT` с путём вне OneDrive (например `C:\venvs\nuclear-materials`).
> Git внутри OneDrive работает, но при одновременной правке с двух компьютеров бывают конфликты — для команды лучше GitHub (приватный репозиторий).

---

## 3. Формат реферата: Typst vs LaTeX vs Word

| | Typst ⭐ рекомендую | LaTeX (XeLaTeX) | Word → PDF |
|---|---|---|---|
| Установка | один файл ~30 МБ | MiKTeX/TeX Live, гигабайты | уже есть (2013) |
| Армянский | любой системный шрифт (GHEA, Sylfaen) | polyglossia + fontspec, настройка | работает |
| Формулы | отличные, синтаксис проще LaTeX | эталон | неудобно |
| Библиография | встроена (BibTeX `.bib`, CSL-стили, вкл. ГОСТ Р 7.0.5-2008, IEEE) | biblatex | вручную |
| Командная работа | git + веб-редактор typst.app (как Overleaf) | Overleaf | файл гоняют туда-сюда |
| Скорость сборки | мгновенно | медленно | — |
| Минус | переносы для армянского не поддерживаются → выравнивание без переносов | тяжёлая установка | формулы, версии, нумерация |

Вывод: **Typst**. Запасной вариант — skill `docx` + Word 2013.

---

## 4. MCP-серверы

| MCP | Зачем | Приоритет | Требует |
|---|---|---|---|
| [arxiv-mcp-server](https://github.com/blazickjp/arxiv-mcp-server) | поиск, загрузка и чтение препринтов arXiv (`cond-mat.mtrl-sci`, `nucl-ex`, `physics.ins-det`) | **высокий** | uv |
| [paper-search-mcp](https://github.com/openags/paper-search-mcp) | единый поиск по arXiv, Crossref, Semantic Scholar, Google Scholar и др.; проверка DOI | средний (частично дублирует skill `paper-lookup`) | uv |
| [Zotero MCP](https://github.com/54yyyu/zotero-mcp) | если команда ведёт **общую библиотеку Zotero** (group library) — Claude читает и цитирует из неё | средний | Zotero 7 + локальный API |
| [Materials Project MCP](https://docs.materialsproject.org/services/ml-and-ai-applications/mcp) (официальный, `mp_api` ≥ 0.46) | кристаллические структуры и свойства для симуляции | только если симуляция = дифракция | бесплатный API-ключ |

**Не нужны:** PowerPoint-MCP (skill `pptx` покрывает), MCP для Geant4/OpenMC (не существует — работаем через Python).
**Для IAEA LiveChart MCP нет**, но есть [REST API](https://nds.iaea.org/relnsd/vcharthtml/api_v0_guide.html) (CSV) — вызываем из Python напрямую.

Подключение на уровне проекта — файл `.mcp.json` в корне (после установки uv):
```json
{
  "mcpServers": {
    "arxiv": { "command": "uvx", "args": ["arxiv-mcp-server"] }
  }
}
```

---

## 5. Skills

### 5.1 Из GitHub: [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)
146 научных навыков. **Ставить выборочно**, иначе лишние навыки засоряют контекст. Для проекта:

| Skill | Для чего |
|---|---|
| `literature-review` | систематический поиск и обзор литературы по каждому методу |
| `citation-management` | проверка метаданных, DOI → BibTeX |
| `paper-lookup` | поиск по 18 научным API (arXiv, Crossref, OpenAlex, Semantic Scholar, Unpaywall…) |
| `scientific-writing` | структура и аудит научного текста |
| `scientific-slides` | структура доклада, тайминг, проверка слайдов |
| `scientific-visualization` + `matplotlib` | рисунки уровня публикации |
| `uncertainty-and-units` | погрешности и единицы в анализе данных симуляции |
| `statistical-analysis` | статистика при анализе результатов |
| `peer-review` | «рецензия» на собственный реферат перед сдачей |
| `pymatgen` | только если симуляция = дифракция |

**Не брать:** `research-lookup` (платный Parallel API), `scientific-schematics` и `infographics` (платный OpenRouter), `molecular-dynamics` (заточен под биомолекулы).

Установка (после одобрения; перед использованием просмотреть SKILL.md — в навыках бывают скрипты):
```powershell
git clone --depth 1 --filter=blob:none --sparse https://github.com/K-Dense-AI/scientific-agent-skills "$env:TEMP\sas"
```
```powershell
git -C "$env:TEMP\sas" sparse-checkout set skills/literature-review skills/citation-management skills/paper-lookup skills/scientific-writing skills/scientific-slides skills/scientific-visualization skills/matplotlib skills/uncertainty-and-units skills/statistical-analysis skills/peer-review
```
```powershell
Copy-Item "$env:TEMP\sas\skills\*" ".claude\skills\" -Recurse
```

### 5.2 Созданы для проекта
| Skill | Что делает |
|---|---|
| `armenian-scientific-writing` | правила армянского научного текста: пунктуация, числа, подписи, стиль + глоссарий RU/EN/HY (термины с ⚠️ проверить у преподавателя) |

### 5.3 Создать позже
| Skill | Когда |
|---|---|
| навык под выбранную симуляцию (физическая модель, формулы, валидация) | после выбора темы симуляции |
| `report-build` (если сборка Typst обрастёт шагами) | при сборке реферата |

---

## 6. Субагенты (`.claude/agents/`)

| Агент | Статус | Роль |
|---|---|---|
| `literature-scout` | ✅ создан | ищет и **проверяет** источники, пополняет `sources/references.bib` и аннотации; не выдумывает ссылки |
| `physics-reviewer` | ✅ создан | проверяет физику: формулы, размерности, числа, исторические факты, соответствие источникам (только чтение) |
| `armenian-editor` | ✅ создан | орфография, пунктуация, единообразие терминов по глоссарию |
| `simulation-engineer` | ⏳ после выбора симуляции | код модели, валидация, воспроизводимость |
| `defense-examiner` | ⏳ перед защитой | задаёт каверзные вопросы «комиссии», проверяет готовность команды |

Как вызывать: «запусти `physics-reviewer` на главу 3» или «пусть `literature-scout` найдёт 3 обзора по мёссбауэровской спектроскопии».

---

## 7. Научные базы данных (для содержания и симуляции)

| Источник | Что даёт |
|---|---|
| [IAEA LiveChart of Nuclides](https://nds.iaea.org/relnsd/vcharthtml/api_v0_guide.html) + API | данные распада, гамма-линии (NAA, Мёссбауэр, ПАС) |
| [NIST: длины рассеяния нейтронов](https://www.ncnr.nist.gov/resources/n-lengths/) | сечения и длины рассеяния для всех изотопов |
| [NIST XCOM](https://physics.nist.gov/PhysRefData/Xcom/html/xcom1.html) | ослабление фотонов в веществе |
| [NIST ESTAR/PSTAR/ASTAR](https://physics.nist.gov/PhysRefData/Star/Text/intro.html) | тормозная способность электронов, протонов, α-частиц |
| [SRIM/TRIM](http://www.srim.org/) + [pysrim](https://pysrim.readthedocs.io/) | прохождение ионов через вещество (работает на Windows) |
| [JANIS (OECD NEA)](https://www.oecd-nea.org/janis/) | нейтронные сечения (ENDF и др.) |
| [Crystallography Open Database](https://www.crystallography.net/cod/) | бесплатные кристаллические структуры (CIF) |
| Materials Project | расчётные структуры и свойства (нужен ключ) |
| Публикации МАГАТЭ (TECDOC, Nuclear Analytical Techniques) | авторитетные обзоры методов |

---

## 8. Инструменты симуляции по кандидатам (на потом)

| Кандидат | Инструменты | Windows |
|---|---|---|
| Нейтронная vs рентгеновская дифракция | numpy, pymatgen (есть расчёт нейтронограмм) | ✅ |
| Нейтронно-активационный анализ | periodictable (оценка активации), radioactivedecay (цепочки распада), lmfit, becquerel (гамма-спектры) | ✅ |
| Позитронная аннигиляция | numpy, scipy, lmfit (своя модель) | ✅ |
| Мёссбауэровская спектроскопия ⁵⁷Fe | numpy, lmfit (своя модель) | ✅ |
| RBS (обратное резерфордовское рассеяние) | numpy + данные о тормозной способности (SRIM/NIST) | ✅ |
| Транспорт нейтронов / радиография методом Монте-Карло | [geant4-pybind](https://pypi.org/project/geant4-pybind) (Windows-wheels есть не для всех версий Python — проверить) | ⚠️ |
| То же, через OpenMC | [OpenMC](https://docs.openmc.org/en/stable/usersguide/install.html) — только Linux/macOS → нужен WSL или Docker | ⚠️ |

---

## Источники анализа
- [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)
- [blazickjp/arxiv-mcp-server](https://github.com/blazickjp/arxiv-mcp-server)
- [openags/paper-search-mcp](https://github.com/openags/paper-search-mcp)
- [54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp)
- [Materials Project — MCP](https://docs.materialsproject.org/services/ml-and-ai-applications/mcp)
- [pysrim docs](https://pysrim.readthedocs.io/)
- [geant4-pybind (PyPI)](https://pypi.org/project/geant4-pybind)
- [OpenMC — установка](https://docs.openmc.org/en/stable/usersguide/install.html)
- [IAEA LiveChart API guide](https://nds.iaea.org/relnsd/vcharthtml/api_v0_guide.html)
- [GHEA Grapalat (fonter.am)](https://fonter.am/en/fonts/ghea-grapalat)
