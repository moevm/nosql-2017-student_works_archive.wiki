# Модель данных
a) Нереляционная модель данных
* Графическое представление\
![](https://github.com/moevm/nosql-2017-student_works_archive/blob/master/one_table.PNG)
* Описание назначений коллекций, типов данных и сущностей\
В данном приложении предусмотрено использование одной коллекции: Archive.\
Она хранит в себе все данные о работах, их авторах и преподавателях, принявших эти работы.\
В данной коллекции имеются следующие поля:
  * "_id", ObjectID, идентификатор работы
  * "title", String, название работы
  * "subject", String, название предмета
  * "grade", Integer "[1-5]?+", оценка за работу
  * "date", Date, дата сдачи
  * "teacher_name", String, ФИО преподавателя
  * "student_id", String, номер зачетной книжки студента
  * "student_name", String, ФИО студента, сдавшего работу
  * "group", String, номер группы студента
  * "file", File, файл с отчетом по проделанной работе
* Оценка удельного объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить)
  * "_id", 12 байт
  * "title", название работы содержит в среднем 20 символов - 20 байт
  * "subject", String, название предмета содержит в среднем 25 символов - 25 байт
  * "grade", Integer, 8 байт
  * "date", Date, 8 байт
  * "teacher_name", String, ФИО преподавателя содержит в среднем 25 символов - 25 байт
  * "student_id", String, номер зачетной книжки содержит 6 символов - 6 байт
  * "student_name", String, ФИО студента содержит в среднем 25 символов - 25 байт
  * "group", String, номер группы содержит 4 символа - 4 байта
  * "file", File, файл в среднем - 3 мб. В среднем для хранения одной работы требуется ( не учитывая размера файла ) 133 байта. И 3 мб для хранения файла.
* Запросы к модели, с помощью которых реализуются сценарии использования
  * Поиск информации по фильтрам, некоторые из них или все могут быть опущены\
db.Archive.find({"title":title, "subject":subject, "date":date, "teacher_name":teacher_name, "student_id":stud_id, "studen_name":stud_name, "group":stud_group})
  * Обновление информации в коллекции,некоторые поля могут быть опущены\
db.Archive.update({"title":title, "subject":subject, "grade":grade, "date":date, "teacher_name":teacher_name, "student_id":stud_id, "studen_name":stud_name, "group":stud_group, "file":file},{$set:{"title":title, "subject":subject, "grade":grade, "date":date, "teacher_name":teacher_name, "student_id":stud_id, "studen_name":stud_name, "group":stud_group, "file":file}})
  * Добавление одного или нескольких элементов\
db.Archive.insert([{"title":title, "subject":subject, "grade":grade, "date":date, "teacher_name":teacher_name, "student_id":stud_id, "studen_name":stud_name, "group":stud_group, "file":file},...,{"title":title, "subject":subject, "grade":grade, "date":date, "teacher_name":teacher_name, "student_id":stud_id, "studen_name":stud_name, "group":stud_group, "file":file}])
  * Удаление элемента из коллекции, некоторые и все поля могут быть опущены\
db.Archive.remove({"title":title, "subject":subject, "grade":grade, "date":date, "teacher_name":teacher_name, "student_id":stud_id, "studen_name":stud_name, "group":stud_group, "file":file})

