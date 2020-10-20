<table class="tg">
<thead>
  <tr>
    <th class="tg-fymr">Модуль</th>
    <th class="tg-fymr">Описание</th>
    <th class="tg-fymr">Состояние</th>
    <th class="tg-fymr">Шаги</th>
    <th class="tg-fymr"><span style="font-weight:700;font-style:normal">Ожидаемый результат</span></th>
    <th class="tg-fymr"><span style="font-weight:700;font-style:normal">Действительный результат</span></th>
    <th class="tg-fymr">Статус</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky">1. Регистрация</td>
    <td class="tg-0pky">Регистрация с пустыми полями</td>
    <td class="tg-0pky">С любого места на сайте <br>доступна кнопка регистрация, <br>если вы еще не вошли. Если вы уже вошли,<br>нажмите выход. <span style="font-weight:400;font-style:normal">Нажать на кнопку регистрации.</span></td>
    <td class="tg-0pky">Не вводить ничего, нажать кнопку "зарегистрироваться".<br></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Нет возможности совершить регистрацию.</span><br><span style="font-weight:400;font-style:normal">Произошла валидация без перезагрузки страницы,</span><br><span style="font-weight:400;font-style:normal">просят указать отсутствующие поля.</span></td>
    <td class="tg-0pky">Как ожидаемый.</td>
    <td class="tg-0pky">Nice</td>
  </tr>
  <tr>
    <td class="tg-0pky"></td>
    <td class="tg-0pky">Регистрация с частично пустыми полями</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Нажать на кнопку регистрации. </span>Ввести одно пустое поле, заполнив все остальные,<br><span style="font-weight:400;font-style:normal">для всех трёх форм поочередно, нажать кнопку "зарегистрироваться". Вместо имени</span><br><span style="font-weight:400;font-style:normal">попробовать ввести пробелы.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Нет возможности совершить регистрацию.</span><br><span style="font-weight:400;font-style:normal">Произошла валидация без перезагрузки страницы,</span><br><span style="font-weight:400;font-style:normal">просят указать отсутствующие поля.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Как ожидаемый.</span></td>
    <td class="tg-0pky">Nice</td>
  </tr>
  <tr>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Регистрация с неверными полями</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Нажать на кнопку регистрации.Ввести поле "Drop database;" в поле Имя, </span><br><span style="font-weight:400;font-style:normal">нажать кнопку "зарегистрироваться".</span></td>
    <td class="tg-0pky">Таблица юзеров не упадет, если попытаться войти в систему,<br>все пройдёт удачно.</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Как ожидаемый.</span></td>
    <td class="tg-0pky">Nice</td>
  </tr>
  <tr>
    <td class="tg-0pky"></td>
    <td class="tg-0pky">Регистрация без подтвеждения смс</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Нажать на кнопку регистрации.</span>Ввести имя, телефон и емейл, вернуться на предыдущую страницу, не подтверждая<br>номер телефона, ввести другое имя с тем же телефоном и email,  <br>нажать кнопку "зарегистрироваться".</td>
    <td class="tg-0pky">Регистрация без подтверждения телефона не произойдет,<br>система позволит поменять юзернейм.</td>
    <td class="tg-0pky">Регистрация произошла без подтверждения телефона,<br>поменять юзернейм нельзя. Пишет "<span style="font-weight:400;font-style:normal">Пользователь с номером "+375445474955" уже существует.</span><br><br><span style="font-weight:400;font-style:normal">Попробуйте авторизоваться еще раз или восстановить пароль"</span></td>
    <td class="tg-0pky">Fail</td>
  </tr>
  <tr>
    <td class="tg-0pky"></td>
    <td class="tg-0pky">Обычное прохождение регистрации</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Нажать на кнопку регистрации.</span><br>Ввести свой настоящий норм телефона, любое валидное имя (например, Ivan),<br>и любую валидную (возможно ненастояющую) почту. Далее ввести в появившее поле для sms код, полученный на телефон.</td>
    <td class="tg-0pky">На телефон получено смс c паролем, после ввода которого <br>успешно произошла регстрация <br>(появилось сообщение об успешной регистрации), а сверху<br>надпись поменялась со слова "Войти" на слово "Выйти".<br>Также вверху появился значок или ссылка на профиль. Перенаправлено на страницу профиля.</td>
    <td class="tg-0pky">Как ожидаемый</td>
    <td class="tg-0pky">Nice</td>
  </tr>
  <tr>
    <td class="tg-0pky">2. Авторизация</td>
    <td class="tg-0pky">Попытка входа с помощью Google Chrome <br>Manage Passwords</td>
    <td class="tg-0pky">С любого места на сайте <br>доступна кнопка входа, <br>если вы еще не вошли. Если вы уже вошли,<br>нажмите выход. Нажать на кнопку входа.</td>
    <td class="tg-0pky">Дважды кликнув на поле ввода мобильного телефона или пароля, появляется<br>подсказка для ввода пароля и телефона. нажав на подсказку, выбираем нужный телефон и нажимаем кнопку войти.<br></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Должен ввестись правильный пароль и мобильный телефон,</span><br><span style="font-weight:400;font-style:normal">пароль должен быть представлен точками. Происходит успешный </span><br><span style="font-weight:400;font-style:normal">вход (</span>сверху надпись поменялась со слова "Войти" на слово "Выйти". <span style="font-weight:400;font-style:normal">Также вверху появился значок или ссылка на профиль. Перенаправлено на страницу профиля.</span>)</td>
    <td class="tg-0pky">Появляется правильный пароль, но вместо мобильного телефона повялется цифра 1. Если<br>повторить операцию, появляется 11, и на третий раз весь телефон.</td>
    <td class="tg-0pky">Fail</td>
  </tr>
  <tr>
    <td class="tg-0pky"></td>
    <td class="tg-0pky">Попытка входа с некорректными данными</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky">Ввести пустые поля, ввести случайные данные (телефон: +375445554433, passwod: 12345), ввести в качестве пароля admin</td>
    <td class="tg-0pky">Должно вывести сообщение об ошибке (неверный логин или пароль) или попросить заполнить отсутствующие поля</td>
    <td class="tg-0pky">As expected</td>
    <td class="tg-0pky">Nice</td>
  </tr>
  <tr>
    <td class="tg-0pky"></td>
    <td class="tg-0pky">Попытка входа с корректными данными</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky">Ввести данные, указанные при регистрации, и пароль, присланный смс.</td>
    <td class="tg-0pky">Успешный вход (сверху надпись поменялась со слова "Войти" на слово "Выйти".<br><span style="font-weight:400;font-style:normal">Также вверху появился значок или ссылка на профиль. Перенаправлено на страницу профиля.)</span></td>
    <td class="tg-0pky">As expected</td>
    <td class="tg-0pky">Nice</td>
  </tr>
  <tr>
    <td class="tg-0pky">3. Изменение пароля</td>
    <td class="tg-0pky">Восстановление пароля</td>
    <td class="tg-0pky">С любого места на сайте <br>доступна кнопка входа, <br>если вы еще не вошли. Если вы уже вошли,<br>нажмите выход. Нажать на кнопку входа, <br>нажать на кнопку "Забыли?"</td>
    <td class="tg-0pky">Ввести корректный телефон, нажать кнопку "получить пароль", ввести полученный пароль из смс.</td>
    <td class="tg-0pky">Успешный вход (сверху надпись поменялась со слова "Войти" на слово "Выйти".<br><span style="font-weight:400;font-style:normal">Также вверху появился значок или ссылка на профиль. Перенаправлено на страницу профиля.)</span></td>
    <td class="tg-0pky">As expected</td>
    <td class="tg-0pky">Nice</td>
  </tr>
  <tr>
    <td class="tg-0pky"></td>
    <td class="tg-0pky">Изменение пароля</td>
    <td class="tg-0pky">Осуществить вход.</td>
    <td class="tg-0pky">зайди на вкладку "мой профиль", далее "изменить пароль". изменить пароль на password. Выйти, войти <br>с использованием нового пароля.</td>
    <td class="tg-0pky">Успешный вход (сверху надпись поменялась со слова "Войти" на слово "Выйти".<br><span style="font-weight:400;font-style:normal">Также вверху появился значок или ссылка на профиль. Перенаправлено на страницу профиля.)</span></td>
    <td class="tg-0pky">As expected</td>
    <td class="tg-0pky">Nice</td>
  </tr>
  <tr>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Изменение пароля на невалидный</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Осуществить вход.</span></td>
    <td class="tg-0pky">зайди на вкладку "мой профиль", далее "изменить пароль". попытаться изменить пароль на невалидный (пробельный), <br>попытаться ввести разные пароли в поля: "новый пароль", "подтверждение нового пароля".<br></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Надпись, что пароль невалидный, смена паролей не произошла</span></td>
    <td class="tg-0pky">произошла смена паролей на 7 пробельных символов.</td>
    <td class="tg-0pky">Fail</td>
  </tr>
  <tr>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Изменение пароля</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Осуществить вход.</span></td>
    <td class="tg-0pky">зайди на вкладку "мой профиль", далее "изменить пароль". <br>попытаться ввести разные пароли в поля: "новый пароль", "подтверждение нового пароля".</td>
    <td class="tg-0pky">Надпись "пароли не совпадают", смена паролей не произошла.</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">As expected</span></td>
    <td class="tg-0pky">Nice</td>
  </tr>
  <tr>
    <td class="tg-0pky">4. Проверка ссылок-контактов</td>
    <td class="tg-0pky">Ссылка на телеграм</td>
    <td class="tg-0pky">С любого места на сайте. Установлена десктопная версия <br>Телеграма.</td>
    <td class="tg-0pky">Нажать на кнопку "написать в телеграм". В открывшеймся диалоговом окне нажимает "открыть телеграм".<br></td>
    <td class="tg-0pky">Открывается чат бот в телеграме 24shop.by</td>
    <td class="tg-0pky">As expected</td>
    <td class="tg-0pky">Nice</td>
  </tr>
  <tr>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Ссылка на скайп</span></td>
    <td class="tg-0pky">С любого места на сайте. Не установлена десктопная вресия<br><br>Скайпа.</td>
    <td class="tg-0pky">Нажать на кнопку "Звонок".</td>
    <td class="tg-0pky">Перенаправляет в веб-версию/предлагает скачать десктоп версию скайпа</td>
    <td class="tg-0pky">Открывается диалоговое окно "Открыть", ничего не происходитю</td>
    <td class="tg-0pky">Nice</td>
  </tr>
</tbody>
</table>