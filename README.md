# Создание базы RAG — n8n + Qdrant

![n8n](https://img.shields.io/badge/n8n-2.46-EA4B71) ![license](https://img.shields.io/badge/license-MIT-green)

Воркфлоу, который загружает документ в векторную базу Qdrant: текст режется на чанки, векторизуется и записывается в коллекцию. Это «склад знаний» для чат-консультанта — сам консультант живёт в соседнем репо [n8n-rag-konsultant](https://github.com/ZolotarevMikhail/n8n-rag-konsultant). Собрано и запущено руками на самохостинг-сервере.

## Что делает

```
Старт (вручную)
      ▼
Документ (Set) ──► Загрузчик данных (JSON) ──► Нарезка на чанки 800/100
                                                       │
                              Эмбеддинги текста ◄──────┘
                                                       │
                                                       ▼
                                        Запись чанков в Qdrant (kwork-faq)
```

| Нода | Тип | Задача |
|---|---|---|
| **Старт (вручную)** | Manual Trigger | Запуск кнопкой: база перезагружается только когда меняем документ |
| **Документ** | Set | Поле `document` — полный текст базы знаний (~1 страница) |
| **Загрузчик данных (JSON)** | Default Data Loader | Берёт все входные данные, поле документа указывать не нужно |
| **Нарезка на чанки 800/100** | Character Text Splitter | Куски по 800 символов с нахлёстом 100 — соседние чанки не теряют контекст |
| **Эмбеддинги текста** | Embeddings OpenAI | Векторизация чанков (модель `text-embedding-3-small`, 1536 измерений) через OpenAI-совместимый эндпоинт |
| **Запись чанков в Qdrant** | Qdrant Vector Store (Insert Documents) | Коллекция `kwork-faq`, партиями по 200 |

Хранилище — самодельный Qdrant-контейнер (v1.20.2) рядом с n8n в одной Docker-сети: `n8n` достучается до него по имени `http://qdrant:6333`, наружу порт не открыт. Коллекция `kwork-faq`: 1536 измерений, метрика Cosine.

## Как запустить у себя

1. **Хранилище**: поднять Qdrant рядом с n8n в той же Docker-сети:
   ```bash
   docker run -d --name qdrant --network n8n_default --restart unless-stopped \
     -v /root/qdrant/storage:/qdrant/storage qdrant/qdrant:v1.20.2
   ```
2. **Импорт**: n8n → Workflows → Create → ⋯ → Import from File → `workflow-sozdanie-bazy.json`. В ноде Qdrant выбрать свою коллекцию (или создать в Qdrant: размер вектора 1536, метрика Cosine).
3. **Креденшалы** (значения — в Credentials, не в коде):
   - Embeddings — любой OpenAI-совместимый ключ + **Base URL этого эндпоинта в том же credential** (важно: один чистый адрес, без хвостов);
   - `Qdrant account` — адрес `http://qdrant:6333` внутри сети Docker.
4. **Свой документ**: в ноде «Документ» вставить текст своей базы знаний → Execute → точки появились в коллекции.

Дальше подключается [чат-консультант](https://github.com/ZolotarevMikhail/n8n-rag-konsultant): он ищет по этой коллекции.

## Файлы

```
├── README.md
├── workflow-sozdanie-bazy.json   — воркфлоу: загрузка документа в Qdrant
└── screenshots/                  — канвас
```

Импорт без секретов: в JSON нет значений ключей — только ссылки на credential (id/имя), проверено перед публикацией.
