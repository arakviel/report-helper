# Конвертер AsciiDoc → DOCX

Простий інструмент для конвертації документів AsciiDoc (.adoc) у формат Word (.docx) з використанням стилів з `template.dotx`.

## Встановлення

Потрібен тільки **Pandoc**:

**macOS:**

```bash
brew install pandoc
```

**Linux (Ubuntu/Debian):**

```bash
sudo apt-get install pandoc
```

**Windows:**
Завантажте інсталятор з [pandoc.org](https://pandoc.org/installing.html)

## Використання

### Базова команда

```bash
pandoc input.adoc -f asciidoc -t docx -o output.docx --reference-doc template.dotx
```

### Приклад

```bash
cd /Users/arakviel/Dev/Projects/CLI/Python/template-generator
pandoc test/sample.adoc -f asciidoc -t docx -o test/output.docx --reference-doc template.dotx
```

## Пояснення Параметрів

| Параметр                        | Опис                          |
| ------------------------------- | ----------------------------- |
| `input.adoc`                    | Вхідний файл AsciiDoc         |
| `-f asciidoc`                   | Формат вхідного файлу         |
| `-t docx`                       | Формат вихідного файлу        |
| `-o output.docx`                | Ім'я вихідного файлу          |
| `--reference-doc template.dotx` | Еталонний документ зі стилями |

## Стилі

Всі стилі визначені в `template.dotx`:

-   Title
-   Heading 1, 2, 3
-   Normal
-   List Paragraph
-   Program Code Listing
-   Table Caption
-   Caption
-   Technical_Drawing
-   Paragraph After The Table

Pandoc автоматично застосовує відповідні стилі до елементів документа.

## Налаштування Стилів

Щоб змінити стилі:

1. Відкрийте `template.dotx` у Microsoft Word
2. Змініть стилі (Ctrl + Alt + Shift + S)
3. Збережіть `template.dotx`
4. Запустіть конвертацію знову

## Troubleshooting

### Помилка: "pandoc: command not found"

Встановіть Pandoc (див. розділ "Встановлення")

### Стилі не застосовуються

Переконайтесь що:

-   Шлях до `template.dotx` правильний
-   Файл `template.dotx` існує і не пошкоджений
