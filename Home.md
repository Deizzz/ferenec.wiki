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

Посмотреть статус подключения, а также список ВСЕХ подключенных SW с разных ресурсов можно с помощью Chrome DevTools:
Application -> Service Workers

![](https://zolushka.unitbean.ru/pics/5c5eabf8d87ae703e9341fd6)

## Где может понадобиться SW?

Для ответ на этот вопрос необходимо посмотреть, какие события можно обрабатывать в SW.
* Fetch - обработка запросов в таргетной страницы
* Push - обработка WebPush notification
* Sync - синхронизация версий SW
* Message - единственный канал связи между SW и основным кодом приложения

### Возможные сценарии использования
Обработка http запросов позволяет нам кешировать данные. Это значит, что при отсутствии доступа к интернету или же ошибки сервера, мы можем отдавать пользователю ранее закешированную информацию. Так же в кеше можно хранить статичные файлы, тем самым создавая offline версию своего сайта, которая будет отрабатывать во время недоступности сервера. 
Я вижу это полезным в следующем случае:
* Клиент оформляет заказ
* Пытается отправить заказ на сервер
* Получает ошибке
* Нервно тыкает по кнопке "Оформить заказ" несколько десятков раз
* Обижается
* Покидает страницу
* Пишет гневный отзыв о том, какие все плохие

В таком кейсе можно настроить работу SW следующим образом:
* Клиент оформляет заказ
* Пытается отправить заказ на сервер
* В SW мы понимает, что нет доступа к серверу
* Кешируем данные о заказе
* Благодарим клиента за заказ и сообщаем, что заказ будет отправлен на сервер сразу после того, как доступ к нему будет восстановлен ( не забываем, что SW работает ВНЕ основного потока, поэтому пользователь может идти дальше по своим делам)
* Как только соединение восстановлено, завершаем заказ и отображаем web-push для клиента "Заказ успешно отправлен на сервер"

Следующий кейс это web пуши. 
Можно настроить работу с firebase (либо генерировать пуши в SW ) и обрабатывать пуши в браузере. Также можно обрабатывать клики по пушам и делать кастомную логику. Про пуши лучше рассказать на примере Золушки, что я и сделаю ниже.

## Работа в SW в Золушке
При разработке call-центра для Золушки необходимо было организовать отображение пушей для операторов, а также обработать клики по пушу для перехода к конкретному диалогу. В firebase уже были зарегистрированы IOS и Android приложения, поэтому создавать мне ничего не пришлось. На момент работы с web push в firebase не нужно было отдельно регистрировать web приложение(как сейчас - не знаю). Необходимо было только интегрировать небольшой скрипт в html код. Тк я работал с react, мне было удобнее работать с npm модулем. К счастью, такой имеется.

```javascript
import * as firebase from "firebase";

//Конфигурация для подключения к firebase
const config = {
    apiKey: "apiKey",
    authDomain: "zolushka-production.firebaseapp.com",
    databaseURL: "https://zolushka-production.firebaseio.com",
    projectId: "zolushka-production",
    storageBucket: "zolushka-production.appspot.com",
    messagingSenderId: "senderId"
};

...

componentWillMount() {
    ...
    this.registerServiceWorker();
    ...
}

...

async registerServiceWorker(){
    let app = firebase.initializeApp(config);
    let messaging = firebase.messaging()
    //Вызывает алерт для получения разрешения отображения пушей
    messaging.requestPermission()
        .then(() => {
            //Запрос токена в firebase
            messaging.getToken()
                .then((currentToken) => {
                    if (currentToken) {
                        //Сохраняем токен для оператора
                        CallCanterOperatorAPI.firebaseToken({token: currentToken})
                        //Сохраняем в localStorage
                        this.setTokenSentToServer(currentToken)
                    }
                })
                .catch((err) => {
                    console.warn('При получении токена произошла ошибка.', err);
                });
    })
    .catch((err) => {
        console.warn('Не удалось получить разрешение на показ уведомлений.', err);
    });
    //Регистрируем SW
    navigator.serviceWorker.register('service-worker.js').then((registration) => {
        messaging.useServiceWorker(registration);
    });
}

...

setTokenSentToServer(currentToken) {
    window.localStorage.setItem(
        'sentFirebaseMessagingToken',
        currentToken ? currentToken : ''
    );
}
```
_App.jsx_