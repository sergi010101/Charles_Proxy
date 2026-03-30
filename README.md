# 🍶 Charles Proxy (<a href="https://intern.demoshopping.ru/"> Тестирование корзины интернет-магазина</a>)

<b>Web Testing</b>

Провел тестирование клиент-серверного взаимодействия веб-приложения, используя техники подмены данных (Breakpoints, Rewrite, Map Local, Map Remote):
<ul>
<li>  <a href="https://drive.google.com/file/d/1w0ZhYyrsKQHWxL_AvN9JNO9oAjPK24ZN/view?usp=drive_link"> Модификация данных в корзине:</a> перехват ответа сервера и динамическое изменение количества товаров (с 2 до 500 товаров) для проверки корректности отображения в UI. </li> 
<li>  <a href="https://drive.google.com/file/d/1Y8mdoD5LmHodo6xstBpFWmJnkaC8JdMr/view?usp=drive_link"> Тестирование обработки ошибок:</a> подмена успешного статуса ответа 200 OK на 403 Forbidden для проверки реакции фронтенда на ограничение доступа.</li> 
<li>  <a href="https://drive.google.com/file/d/1YIdnNYxp9xpOTst_zsUn9TRY2JhzIU7Z/view?usp=drive_link"> Подмена окружений (Map Remote):</a> перенаправление сетевых запросов из Prod-среды в QA-окружение для тестирования.</li> 
 </ul>
 
 
<b>Mobile Testing</b>

Также с помощью Charles Proxy настроил SSL Proxying, установил CA-сертификат, перехватил и динамически модифицировал запросы и ответы в мобильном приложении на эмуляторе Android Studio (Google Pixel Pro, Android 16.0 Baklava): 
<ul>
<li>  <a href="https://drive.google.com/file/d/1bTLHwOPcFByvJnD-L_l8yrJiYmgfB0IL/view?usp=drive_link"> Перехват и модификация HTTP-запроса.</a> </li> 
<li>  <a href="https://drive.google.com/file/d/1TYGnxogEewpDCTM4Ta00A22wkUuV42OQ/view?usp=drive_link"> Подмена URL-адреса на картинку (Rewrite).</a>  </li> 
 </ul>