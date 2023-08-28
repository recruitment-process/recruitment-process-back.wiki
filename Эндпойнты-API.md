# Регистрация пользователя
## /api/signup/
POST запрос:

`
{
    "email":"user@ya.ru",
    "password":"afdhfdh"
}
`

Ответ:

`
{
    "email":"user@ya.ru",
    "password":"afdhfdh"
}
`

status = 201

## Далее переходим по ссылке подтверждения в ТГ, чат backend

# Авторизация пользователя
## /api/login/

POST запрос:

`
{
    "email":"user@ya.ru",
    "password":"afdhfdh"
}
`

Ответ:

`
{
    "Success": "Login successfully",
    "data": data
}
`

status = 200

# Вакансии
## /api/vacancies/<int:pk>/
Методы: **ВСЕ**
### Все вакансии:
GET /api/vacancies/
### Вакансия по id:
GET/PUT/PATCH/DELETE /api/vacancies/5/
### Создание вакансии:
POST /api/vacancies/

`
{

    "vacancy_title": "agaasg",

    "company": "ЫЫЫ",

    "required_experience": "4",

    "employment_type": [           Любое кол-во, мин 1

        "Полная",

        "Частичная",

        "Проектная",

        "Стажировка",

        "Волонтерство",

    ],

    "schedule_work": [           Любое кол-во, мин 1

        "Полная",

        "Частичная",

        "Проектная",

        "Стажировка",

        "Волонтерство",

    ],

    "salary_range": null,

    "about_company": "jjkk",

    "city": "sh",

    "address": "ey",

    "pub_date": "2023-08-28",

    "job_conditions": "444",

    "job_responsibilities": "lu",

    "technology_stack": "re",

    "vacancy_status": [            Одно из 3х

        "draftVacancies",

        "activeVacancies",

        "completedVacancies",

    ],

    "author": "[user33@ya.ru](mailto:user33@ya.ru)",

    "deadline": "2023-08-31",

    "pub_date": "2023-08-28"

}
`

Ответ:

`
{

    "vacancy_title": "agaasg",

    "company": null,

    "required_experience": "4",

    "employment_type": [

        "Полная"

    ],

    "schedule_work": [

        "Полный день"

    ],

    "salary_range": null,

    "about_company": null,

    "city": "Mos",

    "address": null,

    "pub_date": "2023-08-28",

    "job_conditions": null,

    "job_responsibilities": null,

    "technology_stack": "adg",

    "vacancy_status": [

        "draftVacancies"

    ],

    "author": "user33@ya.ru",

    "deadline": "2023-08-31"

}
`
status: 201
# Резюме
## /api/resumes/<int:pk>/
Методы: **ВСЕ**
### Все резюме:
GET /api/resumes/
### Резюме по id:
GET/PUT/PATCH/DELETE /api/resumes/5/
### Создание резюме:
POST /api/resumes/

`
{

    "applicant": 2,

    "job_title": "Python разработчик",

    "work_experiences": [                <- Сейчас не работает

        {

            "start_date": "2020-01-01",

            "position": "Бог",

            "organization": "Heaven"

        }

    ],

    "current_company": "Яндекс",

    "phone_number": "89111234567",

    "relocation": "VZ",

    "gender": "MAN",

    "education": "VN",

    "town": "Бобруйск",

    "bday": "2002-01-01",

    "about_me": "Лучший",

    "citizenship": "РФ",

    "interview_status": "PS"

}
`