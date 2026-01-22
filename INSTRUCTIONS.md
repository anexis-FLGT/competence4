# Инструкции по завершению задания

Проект подготовлен! Все необходимые файлы созданы. Теперь выполните следующие шаги:

## Шаги для выполнения в WSL:

### 1. Откройте проект в VS Code через WSL
- Откройте VS Code
- Нажмите `Ctrl+Shift+P` и выберите "Remote-WSL: Open Folder in WSL"
- Выберите папку проекта: `~/Desktop/competence4` или `/mnt/c/Users/Максим/Desktop/competence4`

### 2. Настройте Git (если еще не настроен)
```bash
git config --global user.name "Ваше Имя"
git config --global user.email "your.email@example.com"
```

### 3. Создайте публичный репозиторий на GitHub
- Перейдите на https://github.com
- Нажмите "New repository"
- Назовите репозиторий (например, `competence4`)
- Выберите "Public"
- НЕ создавайте README, .gitignore или лицензию (они уже есть)
- Нажмите "Create repository"

### 4. Подключите локальный репозиторий к GitHub
```bash
git remote add origin https://github.com/ВАШ_USERNAME/competence4.git
git branch -M main
git commit -m "Initial commit: проект настроен"
git push -u origin main
```

### 5. Проверьте работу программы
```bash
python3 app/main.py
```
Должно вывести: `Hello, world!`

### 6. Сделайте скриншот
- В VS Code откройте терминал
- Запустите `python3 app/main.py`
- Сделайте скриншот экрана VS Code с результатом
- Сохраните скриншот в папку `examples/` (например, `examples/screenshot.png`)

### 7. Отправьте скриншот на GitHub
```bash
git add examples/screenshot.png
git commit -m "Добавлен скриншот работы программы"
git push origin main
```

### 8. Проверьте результат
- Откройте ваш репозиторий на GitHub
- Убедитесь, что видна правильная структура:
  - `/app/main.py`
  - `/examples/` (со скриншотом)
  - `.gitignore`
  - `requirements.txt`
  - `README.md`

## Готово! 
Отправьте ссылку на ваш публичный репозиторий GitHub в качестве ответа на задание.

