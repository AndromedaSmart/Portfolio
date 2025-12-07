# Инструкция по публикации на GitHub

## Шаги для публикации:

### 1. Создайте репозиторий на GitHub

1. Перейдите на https://github.com
2. Нажмите кнопку **"+"** в правом верхнем углу → **"New repository"**
3. Заполните:
   - **Repository name**: `portfolio` (или любое другое имя)
   - **Description**: "Портфолио с проектом MySportStudy"
   - **Visibility**: Public (для бесплатного GitHub Pages) или Private
   - **НЕ** ставьте галочки на "Add a README file", "Add .gitignore", "Choose a license" (у нас уже есть эти файлы)
4. Нажмите **"Create repository"**

### 2. Подключите локальный репозиторий к GitHub

После создания репозитория GitHub покажет инструкции. Выполните следующие команды:

```bash
cd /Users/andreysorokin/Desktop/Portfolio
git remote add origin https://github.com/ВАШ_USERNAME/portfolio.git
git push -u origin main
```

**Замените `ВАШ_USERNAME` на ваш GitHub username и `portfolio` на имя вашего репозитория!**

### 3. Включите GitHub Pages

1. Перейдите в ваш репозиторий на GitHub
2. Нажмите **Settings** (в верхнем меню)
3. В левом меню найдите **Pages**
4. В разделе **Source**:
   - Выберите **Branch**: `main`
   - Выберите **Folder**: `/ (root)`
5. Нажмите **Save**
6. Через несколько минут ваш сайт будет доступен по адресу:
   `https://ВАШ_USERNAME.github.io/portfolio`

### 4. Обновление сайта

После любых изменений в коде:

```bash
git add .
git commit -m "Описание изменений"
git push
```

Сайт автоматически обновится через несколько минут!

---

## Альтернативный способ (через веб-интерфейс GitHub)

Если не хотите использовать командную строку:

1. Создайте репозиторий на GitHub (как в шаге 1)
2. Нажмите **"uploading an existing file"**
3. Перетащите все файлы из папки Portfolio
4. Нажмите **"Commit changes"**
5. Включите GitHub Pages (как в шаге 3)

