1. Установите мавен убедитесь, что он работает.
![Снимок экрана 2022-10-23 162940](https://user-images.githubusercontent.com/90005819/197395044-88ccc29a-bcb0-4ca4-a4e8-d62b6b8f5451.png)
2. Загрузите тестовый проект отсюда [https://github.com/vitalliuss/helloci/tree/master/Java](https://github.com/vitalliuss/helloci/tree/master/Java)  и соберите его мавеном с помощь цели test

Проект успешно собран, вот для примера корректное выполнение тестов:
![image](https://user-images.githubusercontent.com/90005819/197395084-ae560994-ac3b-4670-8ade-7d1c041fbf68.png)
3. Найдите библиотеки junit в папке c:\Users\User_Name\.m2\repository\ и посмотрите на дату создания файлов
![image](https://user-images.githubusercontent.com/90005819/197395177-5fd95ca7-de87-40ff-9ad5-5a7baedf89b3.png)
4.Измените версию junit в файле pom.xml c 4.12 на 4.11 и соберите проект снова. Проверьте, что новая версия библиотеки добавилась в .m2/repository
![image](https://user-images.githubusercontent.com/90005819/197395229-6cdc317a-962c-40d8-a11e-4ac192147069.png)

