# WebScan

Веб-приложение позволяющее выполнять базовую проверку безопасности сайтов на наличие SQL-инъекций. Использует пользовательские полезные нагрузки, sqlmap API и формирует отчёты в формате PDF.

---

## Функционал

- Добавление URL для анализа
- Возможность кастомными SQL-инъекции
- Интеграция с sqlmap API
- Отчёты с оценкой уязвимостей и подробностями
- Экспорт отчёта в PDF
---

## Установка

```bash
  git clone https://github.com/yourname/web-security-scanner.git
  cd web-security-scanner
  touch .env
  #добавить SECRET_KEY=ваш_секретный ключ Django
  nano .env
  python -m venv venv
  source venv/bin/activate  # Windows: venv\Scripts\activate
  pip install -r requirements.txt
```


## Тестовые url примеры для тестирования
* http://testphp.vulnweb.com/listproducts.php?cat=1
* http://demo.testfire.net/search.jsp?query=bank
* http://www.webscantest.com/datastore/search_get.php?search=123
* http://php.testsparker.com/?id=1

## 📝 Пример Payload'ов
```commandline
   payloads = [
    "' OR 1=1 -- ",
    "' AND SLEEP(5) -- ",
    "' UNION SELECT NULL -- ",
    "'; DROP TABLE users --",
    ...
]
```



