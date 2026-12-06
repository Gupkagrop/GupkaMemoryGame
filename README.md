<div align="center">

# 🃏 GupkaMemoryGame

**Классическая десктопная карточная игра «Память» на C++ и библиотеке TXLib (Visual Studio).**

[![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Graphics](https://img.shields.io/badge/Graphics-TXLib-2D6A4F?style=flat)](https://github.com/ded32/TXLib)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=flat&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![IDE](https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91?style=flat)](https://visualstudio.microsoft.com/)

</div>

---

## О проекте

Десктопная игра по поиску парных карт («Memory») на C++ для Windows с графическим интерфейсом на `TXLib`.

- **3 режима сложности:** поле на `12`, `16` или `20` карточек.
- **Структура данных:** состояние и расположение карт хранятся в связном списке (`Node` в `lists.h`) со случайной генерацией пар при старте партии.
- **Управление и эффекты:** выбор карточек кликом мыши (`txMouseX` / `txMouseY`) и звуковые сигналы при совпадении или ошибке (`Beep`).

## Структура репозитория

```text
GupkaMemoryGame/
├── игра Память.sln               # Решение Visual Studio
├── TXLib.h                       # Графическая библиотека TXLib
├── TXLib Help.chm                # Справка по TXLib
└── игра Память/
    ├── игра Память.cpp           # Игровой цикл, отрисовка поля и обработка мыши
    ├── lists.h                   # Связный список карт, генерация и проверка пар
    └── игра Память.vcxproj       # Конфигурация проекта Visual Studio
```

## Запуск

1. Клонируйте репозиторий:
   ```bash
   git clone https://github.com/Gupkagrop/GupkaMemoryGame.git
   ```
2. Откройте `игра Память.sln` в **Visual Studio** (Windows).
3. Соберите и запустите решение (`Ctrl+F5` или `F5`).
