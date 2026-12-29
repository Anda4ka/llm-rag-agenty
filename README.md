<img src="assets/course-banner.svg" width="100%" alt="LLM, RAG и автономные агенты — практический курс на Python и TypeScript">

# LLM, RAG и автономные агенты

Практический курс на Python и TypeScript: вызвать LLM из кода, научить её отвечать по вашим документам, а затем собрать агента с инструментами, памятью и оценкой качества. Это русский перевод курса [starkyru/learn-ai](https://github.com/starkyru/learn-ai).

[Первое упражнение](#первое-упражнение) · [Маршрут](#маршрут-от-llm-к-агентам) · [Модули](#модули) · [Учебный план](CURRICULUM.md) · [Глоссарий](docs/GLOSSARY.md)

## Статус перевода

| Что                      | Состояние                                                                                                            |
| :----------------------- | :------------------------------------------------------------------------------------------------------------------- |
| **Уроки и документация** | Переведены на русский. Часть заголовков и терминов осталась на английском.                                           |
| **Код**                  | Без изменений: комментарии, подсказки в заготовках и промпты на английском.                                          |
| **Версия оригинала**     | [`6590fb2`](https://github.com/starkyru/learn-ai/tree/6590fb29060d514ace07795f2a78f21bcaf4e01a) от 2 июля 2026 года. |
| **Ещё не перенесены**    | Модули, которые появились в оригинале позже: 07b, 16b, 20b и 21b.                                                    |
| **Лицензия**             | [MIT](LICENSE), © 2026 starkyru — как у оригинала.                                                                   |

## Кому подойдёт

- **Разработчикам**, которые пишут на Python или TypeScript и хотят встроить LLM в своё приложение.
- **Тем, кто уже вызывает API моделей**, но хочет понять, что происходит внутри RAG и агентов.
- **Тем, кто готовится к собеседованиям** по LLM и ML: теория разобрана в дополнительных модулях.

Опыт в машинном обучении не нужен. Платный API тоже: основной маршрут можно начать на локальной модели через Ollama.

## Первое упражнение

Понадобятся Git, [uv](https://docs.astral.sh/uv/) и [Ollama](https://ollama.com). Ollama должна быть запущена.

```bash
git clone https://github.com/Anda4ka/llm-rag-agenty.git
cd llm-rag-agenty
cp .env.example .env
ollama pull llama3.2
uv sync
uv run python modules/00-setup/py/hello.py
```

Скрипт отправит модели один вопрос и покажет провайдера, модель, ответ и расход токенов:

```text
Provider : ollama
Model    : llama3.2
Prompt   : Explain what a large language model is, in 2 sentences.

A large language model is a type of artificial intelligence (AI) designed to…

Tokens   : input=39  output=78
```

<details>
<summary><strong>То же самое на TypeScript</strong></summary>

Нужны Node.js 20+ и pnpm. После клонирования, создания `.env` и загрузки модели:

```bash
pnpm install
pnpm build:core
pnpm tsx modules/00-setup/ts/hello.ts
```

</details>

<details>
<summary><strong>Другой провайдер вместо Ollama</strong></summary>

Курс работает с Ollama, LM Studio, NVIDIA NIM, Google Gemini, OpenAI и Anthropic. Укажите `LLM_PROVIDER` и ключ в `.env`; код упражнений менять не нужно. Где взять ключи и какие тарифы бесплатны, написано в [модуле 00](modules/00-setup/README.md).

У Anthropic нет API для эмбеддингов, поэтому для модулей 04 и 05 выберите другого провайдера. Для Ollama загрузите ещё одну модель: `ollama pull nomic-embed-text`.

</details>

Дальше откройте [урок модуля 00](modules/00-setup/README.md): там сравнение провайдеров и потоковый вывод.

## Маршрут: от LLM к агентам

| Этап                  | Модули                                                                                                                                                         | Что вы соберёте                                                               |
| :-------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------- |
| **1. Интеграция LLM** | [00](modules/00-setup/README.md) → [01](modules/01-fundamentals/README.md) → [02](modules/02-llm-integration/README.md) → [03](modules/03-prompting/README.md) | Чат с потоковым выводом, структурированными ответами и вызовом инструментов.  |
| **2. Поиск и RAG**    | [04](modules/04-embeddings-vectors/README.md) → [05](modules/05-rag/README.md)                                                                                 | Векторный индекс с нуля, затем ответы по документам со ссылками на источники. |
| **3. Агенты**         | [06](modules/06-agents/README.md) → [07](modules/07-advanced-production/README.md)                                                                             | Цикл ReAct с нуля, агент на LangGraph, затем оценка, трассировка и API.       |

После этого выбирайте темы из модулей 08–22 и завершите курс [своим проектом](modules/23-capstone/README.md). Ориентир по темпу — один модуль в неделю; на 04–06 заложите больше времени.

## Модули

В каждом модуле есть урок в `README.md` и упражнения в папках `py/` и `ts/`. Большинство файлов — заготовки: ключевую часть вы пишете сами, а готовность проверяете по списку в конце урока.

**Глубина заданий**

- 🟢 **Приложение** — собрать рабочее решение на готовых библиотеках.
- 🟡 **Баланс** — собрать приложение и написать одну ключевую часть вручную.
- 🔴 **С нуля** — реализовать сам механизм без библиотеки, которая делает это за вас.

Если в модуле есть 🟢, начните с него. Задания 🔴 можно отложить и вернуться к ним позже.

### Основа: 00–07

| №   | Модуль                                                          | Что внутри                                              | Глубина  |
| :-- | :-------------------------------------------------------------- | :------------------------------------------------------ | :------- |
| 00  | [Настройка и провайдеры](modules/00-setup/README.md)            | Первый запрос, шесть провайдеров, стриминг              | 🟢       |
| 01  | [Основы LLM](modules/01-fundamentals/README.md)                 | Токенизатор BPE, эмбеддинги, attention, сэмплирование   | 🟡 🔴    |
| 02  | [Интеграция LLM](modules/02-llm-integration/README.md)          | Чат, структурированный вывод, инструменты, стоимость    | 🟢 🟡    |
| 03  | [Промптинг и паттерны](modules/03-prompting/README.md)          | Few-shot, chain-of-thought, оценка промптов             | 🟢 🟡    |
| 04  | [Эмбеддинги и векторы](modules/04-embeddings-vectors/README.md) | Свой векторный индекс, Chroma и Qdrant, гибридный поиск | 🟢 🟡 🔴 |
| 05  | [RAG](modules/05-rag/README.md)                                 | Поиск, переранжирование, цитаты, оценка ответов         | 🟢 🟡    |
| 06  | [Агенты](modules/06-agents/README.md)                           | ReAct, инструменты, память, LangGraph, мультиагентность | 🟢 🟡 🔴 |
| 07  | [Продакшен](modules/07-advanced-production/README.md)           | Оценка, трассировка, кеширование, API                   | 🟢 🟡    |

<details>
<summary><strong>Специализация: 08–23</strong></summary>

| №   | Модуль                                                                  | Что внутри                                          | Глубина  |
| :-- | :---------------------------------------------------------------------- | :-------------------------------------------------- | :------- |
| 08  | [Классификация](modules/08-classification/README.md)                    | LLM, эмбеддинги с ML и softmax с нуля               | 🟢 🟡 🔴 |
| 09  | [Компьютерное зрение](modules/09-computer-vision/README.md)             | CLIP, мультимодальные LLM, свёртка                  | 🟢 🟡 🔴 |
| 10  | [Генерация изображений](modules/10-image-generation/README.md)          | Text-to-image, inpainting, диффузия                 | 🟢 🟡 🔴 |
| 11  | [Загрузка документов](modules/11-document-ingestion/README.md)          | PDF и HTML, очистка, чанки, инкрементальный индекс  | 🟢 🟡    |
| 12  | [Text-to-SQL](modules/12-text-to-sql/README.md)                         | Запросы к базе на естественном языке и их проверка  | 🟢 🟡    |
| 13  | [Fine-tuning](modules/13-fine-tuning/README.md)                         | SFT, LoRA, подготовка данных, дистилляция           | 🟢 🟡 🔴 |
| 14  | [Локальный инференс](modules/14-local-inference-optimization/README.md) | Квантизация, батчинг, KV-кеш, маршрутизация         | 🟢 🟡 🔴 |
| 15  | [Рассуждения модели](modules/15-reasoning-test-time-compute/README.md)  | Reasoning-модели, self-refine, цена и задержка      | 🟢 🟡    |
| 16  | [Контекстная инженерия](modules/16-context-engineering/README.md)       | Бюджет токенов, кеш промптов, сжатие истории        | 🟢 🟡    |
| 17  | [MCP и API агентов](modules/17-mcp/README.md)                           | Свой MCP-сервер, подключение к агенту, безопасность | 🟢 🟡    |
| 18  | [Computer use](modules/18-computer-use/README.md)                       | Браузерные агенты по скриншотам и DOM               | 🟢 🟡    |
| 19  | [Аудио и речь](modules/19-audio-speech/README.md)                       | Распознавание, синтез, голосовой репетитор          | 🟢 🟡    |
| 20  | [Безопасность ИИ](modules/20-ai-security/README.md)                     | Prompt injection, права доступа, red teaming        | 🟢 🟡 🔴 |
| 21  | [LLMOps и оценка](modules/21-llmops-eval/README.md)                     | Наборы для оценки, эксперименты, проверка в CI      | 🟢 🟡    |
| 22  | [UX AI-продуктов](modules/22-ai-product-ux/README.md)                   | Стриминг в UI, источники, обратная связь            | 🟢 🟡    |
| 23  | [Финальный проект](modules/23-capstone/README.md)                       | Своё приложение по критериям оценки                 | —        |

Модули 09, 10, 13 и 19 по умолчанию используют облачные API. Локальный вариант необязателен и загружает большие веса моделей.

</details>

<details>
<summary><strong>Дополнительные модули: теория, RAG, агенты, выравнивание</strong></summary>

| №   | Модуль                                                              | Что внутри                                              | Глубина  |
| :-- | :------------------------------------------------------------------ | :------------------------------------------------------ | :------- |
| 01b | [Классический ML](modules/01b-ml-foundations/README.md)             | Регрессия, кросс-валидация, ROC/AUC, k-means            | 🟢 🟡 🔴 |
| 01c | [Глубокое обучение](modules/01c-deep-learning/README.md)            | Autograd, оптимизаторы, регуляризация, RNN              | 🟡 🔴    |
| 01d | [Архитектура Transformer](modules/01d-transformer/README.md)        | Multi-head attention, блок декодера, KV-кеш             | 🟡 🔴    |
| 01e | [Деревья и ансамбли](modules/01e-trees-ensembles/README.md)         | CART, случайный лес, градиентный бустинг                | 🟢 🟡 🔴 |
| 01f | [Вероятность и статистика](modules/01f-stats-foundations/README.md) | Байес, MLE, A/B-тесты, PCA                              | 🟢 🟡 🔴 |
| 05b | [Продвинутый RAG](modules/05b-advanced-rag/README.md)               | Contextual Retrieval, CRAG, Self-RAG, GraphRAG          | 🟡 🔴    |
| 06b | [LangGraph](modules/06b-langgraph/README.md)                        | Состояние, прерывания, подграфы, time travel            | 🟢 🟡 🔴 |
| 06c | [Агентские фреймворки](modules/06c-agent-frameworks/README.md)      | LangChain, CrewAI, AutoGen, LlamaIndex, Semantic Kernel | 🟢 🟡    |
| 06d | [Память агента](modules/06d-agent-memory/README.md)                 | Эпизоды, факты, сущности, срок хранения                 | 🟢 🟡 🔴 |
| 13b | [Пост-обучение и выравнивание](modules/13b-alignment/README.md)     | Модель вознаграждения, RLHF, DPO                        | 🟢 🟡 🔴 |

</details>

Некоторым модулям нужны дополнительные Python-пакеты, например `uv sync --extra vectors` для 04 и 05 или `uv sync --extra agents` для 06. Все наборы с номерами модулей перечислены в [`pyproject.toml`](pyproject.toml).

## Проекты и помощь в учёбе

- [**news-agent**](projects/news-agent/README.md) — Telegram-агент, который собирает новости по теме и публикует дайджест. Хороший проект после модуля 06.
- [**tutor**](projects/tutor/README.md) — консольный репетитор: отвечает на вопросы по урокам и проводит экзамен. Работает и на Ollama.
- [**`/tutor` и `/exam`**](docs/TUTOR_AND_EXAM.md) — то же самое в виде команд Claude Code.

## Как помочь переводу

Нашли опечатку, неточный термин или сломанную разметку? [Создайте issue](https://github.com/Anda4ka/llm-rag-agenty/issues) или пришлите pull request.

- Укажите файл и фразу; для спорного термина добавьте ссылку на то же место в оригинале.
- Не переводите имена функций, команды, пути и переменные окружения.
- Сверяйте термины с [глоссарием](docs/GLOSSARY.md), а перед отправкой запустите `pnpm exec prettier --check <файл>`.
- Ошибки в самих упражнениях сначала проверьте в [оригинале](https://github.com/starkyru/learn-ai): если они есть и там, сообщите автору курса.

Автор оригинального курса — [starkyru](https://github.com/starkyru). Перевод распространяется по той же [лицензии MIT](LICENSE).
