```
# Все привязанные школы
https://dnevnik2.petersburgedu.ru/api/journal/institution/related-institution-list
# Все привязанные районы
https://dnevnik2.petersburgedu.ru/api/journal/institution/related-jurisdiction-list
# Все привязанные дети
https://dnevnik2.petersburgedu.ru/api/journal/person/related-child-list
# Все привязанные классы
https://dnevnik2.petersburgedu.ru/api/journal/group/related-group-list
# Информация о классном руководителе
https://dnevnik2.petersburgedu.ru/api/journal/person/get-classroom-teacher/{group_id}
# Все учителя
https://dnevnik2.petersburgedu.ru/api/journal/teacher/list
params={'p_educations[]': "{education_id}", "p_page": "1"}
# Список всех предметров
https://dnevnik2.petersburgedu.ru/api/journal/subject/list-studied
params={"p_groups[]": "{group_id}"}
# Все оценки
https://dnevnik2.petersburgedu.ru/api/journal/estimate/table
params={"p_educations[]": "{education_id}"}
# Домашние задания
https://dnevnik2.petersburgedu.ru/api/journal/lesson/list-by-education
params={
'p_educations[]': "{education_id}", "p_page": "1", "p_datetime_from": "20.04.2026 00:00:00", "p_datetime_to": "26.04.2026 23:59:59"}
```


