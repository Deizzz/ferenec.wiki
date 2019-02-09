# Service worker и где он может пригодиться. Пример использования в Золушке(call-center).

**Service Worker** (далее SW) - это JS-скрипт, который выполняется браузером в фоновом режиме отдельно от основной страницы. Он запускается в, так называемом, worker контексте, поэтому у него нет доступа к DOM и он работает в потоке, отдельном от основного потока, т.е. его работа не блокирует наш основной поток. У SW нет доступа к Local и Session Storage, но есть доступ к IndexedDB.

## Как установить SW

### Область видимости

SW имеет определенную область видимости, которая зависит от пути, в котором он лежит. Например, если sw.js лежит в коренной папке нашего проекта ( / ), то его областью видимости будут все JS-файлы проекта. Если же он лежит в /src/scenes/, то его область видимости ограничивается данной папкой. 

### Установка SW
Для того, чтобы SW заработал, он должен пройти обряд посвящения:
1. Регистрация
2. Установка
3. Активация

Ниже приведен пример установки SW (sw.js)


```javascript
//Проверяем поддержку SW браузером
if ('serviceWorker' in navigator) {
    // Весь код регистрации у нас асинхронный. 
    navigator.serviceWorker.register('./sw.js')
      .then(() => navigator.serviceWorker.ready.then((worker) => {
        worker.sync.register('syncdata');
      }))
      .catch((err) => console.log(err));
}
```
_index.js_

```javascript
//Базовые события SW
self.addEventListener('install', (event) => {
    console.log('Установлен');
});

self.addEventListener('activate', (event) => {
    console.log('Активирован');
});

self.addEventListener('fetch', (event) => {
    console.log('Происходит запрос на сервер');
});

self.addEventListener('push', (event) => {
    console.log('Я поймал web-push!');
});
```
_sw.js_




## Где может понадобиться SW?

Для ответ на этот вопрос необходимо посмотреть, какие события можно обрабатывать в SW.
* Fetch - обработка запросов в таргетной страницы
* Push - обработка WebPush notification
* Sync - синхронизация версий SW

