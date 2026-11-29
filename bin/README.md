# Запуск и проверка

`kr104.exe` запускается в Windows x64. Открой PowerShell в папке проекта, где лежит `main.cpp`.

```powershell
.\bin\kr104.exe
.\bin\kr104.exe --test
.\bin\kr104.exe --csv check.csv
```

Первая команда печатает девять строк с результатами. Вторая должна вывести четыре строки с `PASS`. Третья сохраняет новую таблицу в `check.csv`. Сравнить её с таблицей проекта можно командой `fc.exe /b check.csv results\results.csv`.
