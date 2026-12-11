# Источники и границы исследования

Основные источники просмотрены 26 ноября 2026 года; источники WCAG по клавиатуре и масштабированию дополнены и проверены 11 декабря 2026 года.

## Объект документации

- [Репозиторий backend, закреплённый коммит](https://github.com/MarkovFedor/mvp-delivery-backend/tree/89a3abe1c0ff8a86bf2aad9f09bc91669c58941f): README, `docker-compose.yml`, `Makefile`, конфигурация, маршруты, схемы и сервис заказов. Источник фактов о продукте.
- [Обработчик статусов](https://github.com/MarkovFedor/mvp-delivery-backend/blob/89a3abe1c0ff8a86bf2aad9f09bc91669c58941f/app/api/v1/endpoints/restaurant_orders.py) и [сервис заказов](https://github.com/MarkovFedor/mvp-delivery-backend/blob/89a3abe1c0ff8a86bf2aad9f09bc91669c58941f/app/services/order_service.py): источник пути, ответов и ограничений.

## Примеры и методология

- [Стайлгайд Travel Buddy Finder](https://xsini.github.io/style-guide-project/): изучены главная страница и конфигурация навигации. Полезны явная область применения, приоритет фактов о версии, терминология, шаблоны и протокол апробации. В этом проекте подход адаптирован к backend и API; особенности Travel Buddy Finder не перенесены как факты о доставке еды.
- [Google developer documentation style guide: Highlights](https://developers.google.com/style/highlights): активный залог, понятные действия, осмысленные ссылки и оформление кода. Англоязычные орфографические нормы не переносятся в русский текст.
- [Diátaxis](https://diataxis.fr/): разделение документации по потребности читателя на обучение, практические инструкции, справочник и объяснение.

## Доступность

- [W3C WAI: заголовки](https://www.w3.org/WAI/tutorials/page-structure/headings/), [доступное письмо](https://www.w3.org/WAI/tips/writing/), [изображения](https://www.w3.org/WAI/tutorials/images/) и [таблицы](https://www.w3.org/WAI/tutorials/tables/): основания правил отдельного раздела доступности. Рекомендации не являются подтверждением соответствия всего сайта WCAG.

- [WCAG 2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html), [2.1.2 No Keyboard Trap](https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html) и [2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html): основания проверки управления с клавиатуры, выхода из компонентов и видимого фокуса.
- [WCAG 1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) и [1.4.10 Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html): увеличение текста до 200 % и отдельная проверка переразмещения при ширине 320 CSS-пикселей.

## Инструменты

- [MkDocs: публикация](https://www.mkdocs.org/user-guide/deploying-your-docs/): сборка статического сайта и публикация.
- [GitHub Pages: собственные workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages): публикация артефакта через Actions с отдельным заданием deploy.
- [PyMarkdown](https://pymarkdown.readthedocs.io/): проверка структуры Markdown.

## Недоступные материалы

Презентация из папки лабораторной не предоставлена; её изучение не подтверждается. Полное [условие лабораторной](https://docs.google.com/document/d/1f_cpC123o44rXLGLFF_3DaAWOVB5o44w-ZspRmkvrvg/edit?tab=t.0), включая пункты 11.5–12, прочитано 11 декабря 2026 года. Теория подготовлена по открытым источникам выше.
