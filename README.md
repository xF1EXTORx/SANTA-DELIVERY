# 🎁 SANTA DELIVERY 0.2.23

Бесплатная пиксельная аркада F1EXTOR GAMES о доставке новогодних подарков. Доставляйте подарки по адресам, собирайте монеты и соревнуйтесь с другими курьерами в зимнем городе. **До 8 курьеров: обучение, тренировка против трёх ботов, кооператив, индивидуальное и командное соревнование, турнир на выбывание.**

[Скачать](#download) · [Как играть](#play) · [Управление](#controls) · [История обновлений](#history)

<a id="download"></a>
**[Скачать SANTA DELIVERY 0.2.23 для Windows x64 · EXE, 11,6 МБ](https://github.com/xF1EXTORx/SANTA-DELIVERY/raw/refs/heads/main/SANTA_DELIVERY_0.2.23.exe)**

Актуальная версия — **0.2.23**, 1 января 2027 года.

На Windows 10 или 11 x64 скачайте и запустите `SANTA_DELIVERY_0.2.23.exe`. Для запуска требуется [Microsoft Edge WebView2 Runtime x64](https://developer.microsoft.com/microsoft-edge/webview2/#download). Игра также доступна в [F1EXTOR GAMES](https://github.com/xF1EXTORx/F1EXTOR-GAMES) 0.6.7: обновление устанавливается по кнопке в каталоге.

<a id="play"></a>
## Как играть

- **Быстрая игра** — создание индивидуального матча (каждый за себя) или вход по коду.
- **Командная игра** — создание матча двух команд или вход по коду. Участники выбирают команду в лобби.
- **Создать лобби** — интернет-комната с настройками матча; **Присоединиться к лобби** — вход по приглашению.
- **Обучение** — основы доставки или тренировочный матч против трёх ботов без интернета.
- Подтвердите готовность и начните смену. Хосту нужно держать игру открытой до конца матча.
- Забирайте подарки на складе, доставляйте их по указанным адресам, собирайте монеты. Золотой подарок приносит двойные очки.
- В соревновании доступен турнир на выбывание; выбывшие наблюдают за матчем.

Интернет-лобби работают экспериментально через PeerJS/WebRTC, хостом является компьютер создателя комнаты. Локальный LAN-режим убран. Пока вход только по коду; автоматический поиск матчей и пати появятся после подключения общей сетевой инфраструктуры F1EXTOR GAMES. Подключение из разных сетей зависит от NAT и доступности сервиса.

<a id="controls"></a>
## Управление

| Клавиши | Действие |
| --- | --- |
| **WASD** | Движение |
| **E** | Взять, подобрать, сдать у нужного дома или положить подарок |
| **Пробел** | Удар или блок в соревновании. При зелёной подсказке нажмите один раз для блока |
| **Мышь** | Меню и настройки |
| **F11 / Esc** | Переключение полноэкранного и оконного режимов |

За каждые две доставки скорость курьера увеличивается на 5% (до +15% за смену). На карте происходят волна машин, метель, гололёд и праздничный бонус. Звуки и музыка настраиваются отдельно. При запуске через лаунчер используется никнейм из локального профиля. Выбитый подарок на дороге приносит ×1,5, золотой — ×2; склад после потери закрыт на 10 секунд.

При ошибке запуска проверьте `exception.txt` рядом с игрой. Автоматические тесты игровой логики, интерфейсных действий, ботов и локального сетевого протокола прошли. Запуск EXE на Windows и интернет-матч с двух разных ПК ещё не подтверждены.

<a id="history"></a>
## История обновлений

Ниже — основные изменения, включая внутренние тестовые сборки. Для скачивания предназначена актуальная версия в начале страницы.

| Версия | Основные изменения |
| --- | --- |
| **0.2.23** (актуальная) | Новое меню, отдельные индивидуальные и командные интернет-матчи по коду, обучение и прямой запуск тренировки с ботами. LAN убран, PeerJS остаётся экспериментальным. |
| 0.2.22 | Турнир на выбывание, наблюдение выбывших, управление WASD/E/пробелом, обновлённые перехваты, подарки на дороге и логика ботов. |
| 0.2.19 | Исправлены отображение окна при старте и проверка полноэкранного режима; улучшена диагностика запуска в exception.txt. Сохранены управление мышью, удары, блоки, кража подарков и сетевые режимы. |
| 0.2.18 | Новогодняя кнопка звука с быстрым отключением и регуляторами; управление мышью, удары и блоки; убраны рывок и восклицательные знаки; никнейм из профиля лаунчера; изменён полноэкранный запуск. |
| 0.2.17 | Экспериментальные интернет-лобби через PeerJS/WebRTC, приглашение по коду без отдельного VPS; ярлык SANTA DELIVERY. |
| 0.2.16 | Имя EXE и ярлыка без версии, журнал ошибок exception.txt; локальный хост и LAN-приглашения. |
| 0.2.15 | Переработка графики карты и меню, восемь расцветок Сант, анимация бега, золотой маршрут, складское лобби, снег и освещение, исправление LAN. |
| 0.2.14 | Новая многоразмерная иконка Windows; подготовлен концепт новой графики. |
| 0.2.13 | Переработаны меню и звук, справка по управлению и сети, два музыкальных трека, локальные приглашения без Cloudflared. |
| 0.2.12 | Регуляторы по наведению, переключатель экрана и полноэкранный запуск по умолчанию. |
| 0.2.11 | Два новых музыкальных трека, обновлённый HUD, полоса времени, настройки и возврат в главное меню. |
| 0.2.10 | Компактное меню на больших экранах, упрощена верхняя панель, убран TEST из имени файла. |
| 0.2.9 | Крупнее кнопки, одиночный режим с ботами, настройки звука и экрана, выход с подтверждением. |
| 0.2.8 | Внутренний эксперимент с онлайн-приглашениями через временный Cloudflare-туннель (впоследствии удалён). |
| 0.2.7 | Первый публичный релиз. Оригинальная зимняя музыка, имя файла Santa Delivery.exe. |
| 0.2.6 | Машины припаркованы у обочин, ёлки отдельно на снегу, платформы убраны. |
| 0.2.5 | Ёлки и припаркованные машины стали проходимым декором; добавлены два домика. |
| 0.2.4 | Тематические здания с крупными вывесками в стиле склада. |
| 0.2.3 | Гололёд, праздничный бонус, последние пять секунд со звуковым отсчётом, прогрессия скорости и монеты. |
| 0.2.2 | Личная статистика сверху, обратный отсчёт игровых событий. |
| 0.2.1 | Компактные регуляторы, плавная громкость, возврат хоста в лобби, адаптация интерфейса к большому экрану. |
| 0.2.0 | Новое название SANTA DELIVERY, значок и анимация лобби. |
| 0.1.9 | Повторная правка автозапуска музыки. |
| 0.1.8 | Полноэкранный запуск по умолчанию. |
| 0.1.7 | Восемь зимних фоновых треков, звук и уведомление за получение заряда рывка. |
| 0.1.6 | Новогодняя карта, подарки, разноцветные Деды Морозы, более лёгкие боты, оптимизация размера. |
| 0.1.5 | Режим против трёх ботов, золотой подарок на карте, волна машин и заряды рывка. |
| 0.1.4 | Командное соревнование, перехват подарков, новые события и нижняя панель звука. |
| 0.1.3 | Кнопка полного экрана, улучшенное масштабирование и обновлённая музыка. |
| 0.1.2 | Исправление музыкального скрипта, независимая громкость эффектов и музыки. |
| 0.1.1 | Экспериментальная сборка с музыкальным сопровождением и сетевым лобби. |
| 0.1.0 | Первый прототип пиксельной доставки в ночном городе. |

## Авторские права

© 2026–2027 [F1EXTOR](https://twitch.tv/f1extor). Все права защищены. Исходный код не публикуется. Распространение модифицированных сборок без разрешения автора не допускается.

<details>
<summary>Лицензии сторонних компонентов</summary>

```text
Go runtime
License: Go
 Copyright © 2009 The Go Authors. All rights reserved.
 .
 Redistribution and use in source and binary forms, with or without
 modification, are permitted provided that the following conditions are
 met:
 .
    * Redistributions of source code must retain the above copyright
 notice, this list of conditions and the following disclaimer.
    * Redistributions in binary form must reproduce the above
 copyright notice, this list of conditions and the following disclaimer
 in the documentation and/or other materials provided with the
 distribution.
    * Neither the name of Google Inc. nor the names of its
 contributors may be used to endorse or promote products derived from
 this software without specific prior written permission.
 .
 THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
 "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
 LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
 A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
 OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
 SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
 LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
 DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
 THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
 (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
 OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
 .

github.com/jchv/go-webview2@v0.0.0-20260205173254-56598839c808/LICENSE
MIT License

Copyright (c) 2020 John Chadwick
Some portions Copyright (c) 2017 Serge Zaitsev

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

github.com/jchv/go-webview2@v0.0.0-20260205173254-56598839c808/webviewloader/sdk/LICENSE.txt
Copyright (C) Microsoft Corporation. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * The name of Microsoft Corporation, or the names of its contributors 
may not be used to endorse or promote products derived from this
software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
github.com/jchv/go-winloader@v0.0.0-20250406163304-c1995be93bd1/LICENSE.md
# ISC License

Copyright © 2021, John Chadwick <john@jchw.io>

Permission to use, copy, modify, and/or distribute this software for any purpose with or without fee is hereby granted, provided that the above copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.

golang.org/x/sys@v0.33.0/LICENSE
Copyright 2009 The Go Authors.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * Neither the name of Google LLC nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

Music and pixel art are original assets created for SANTA DELIVERY.

PeerJS 1.5.5
Copyright (c) 2015 Michelle Bu and Eric Zhang, http://peerjs.com

(The MIT License)

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

</details>
