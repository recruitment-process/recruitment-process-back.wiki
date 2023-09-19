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

'
[

    {

        "vacancy_title": "Сметчик",

        "company": "Jenkins",

        "required_experience": "1",

        "employment_type": [

            "Полная",

            "Стажировка"

        ],

        "schedule_work": [

            "Офис"

        ],

        "salary_range": {

            "min": 60000,

            "max": 70000

        },

        "city": "Москва",

        "technology_stack": "Внимательность",

        "deadline": "2023-12-28"

    },

    {

        "vacancy_title": "Фронтенд",

        "company": "Студия 42",

        "required_experience": "3",

        "employment_type": [

            "Проектная",

            "Стажировка"

        ],

        "schedule_work": [

            "Офис"

        ],

        "salary_range": {

            "min": 70000,

            "max": 80000

        },

        "city": "Москва",

        "technology_stack": "Энергичность",

        "deadline": "2023-11-10"

    }

]

'

### Вакансия по id:
GET/PUT/PATCH/DELETE /api/vacancies/5/

'
{

    "vacancy_title": "Сметчик",

    "company": {

        "company_title": "Jenkins",

        "website": "http://jenscompany.ru"

    },

    "author": "mo@mail.ru",

    "required_experience": "1",

    "employment_type": [

        "PO",

        "ST"

    ],

    "schedule_work": [

        "P"

    ],

    "salary": [

        60000,

        70000

    ],

    "city": "Москва",

    "education": [

        "VS"

    ],

    "pub_date": "2023-08-29",

    "job_conditions": "Страховка",

    "job_responsibilities": "Составление смет",

    "technology_stack": "Внимательность",

    "vacancy_status": "A",

    "deadline": "2023-12-28"

}
'

### Создание вакансии:
POST /api/vacancies/

`
{

    "vacancy_title": "Дизайнер",

    "company": {

        "company_title": "Студия 42",

        "website": "http://42studio.ru"

    },

    "author": "r2i@mail.ru",

    "required_experience": "3",

    "employment_type": [

        "PR",

        "ST"

    ],

    "schedule_work": [

        "P"

    ],

    "salary": [

        70000,

        80000

    ],

    "city": "Москва",

    "education": "SR",

    "pub_date": "2023-08-29",

    "job_conditions": "ДМС",

    "job_responsibilities": "Отрисовка макетов",

    "technology_stack": "Энергичность",

    "vacancy_status": "A",

    "deadline": "2023-11-10"

}

`


# Резюме **В ТЕКУЩЕЙ ВЕРСИИ НЕ ИСПОЛЬЗУЕТСЯ**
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

# Кандидат

GET
## http://127.0.0.1:8000/api/vacancies/id/candidates/

'
[

    {

        "first_name": "Андрей",

        "last_name": "Попов",

        "patronymic": "Иванов",

        "cur_position": "Дизайнер",

        "work_experiences": "2",

        "last_job": "Рога и копыта",

        "interview_status": "PS",

        "custom_status": null

    },

    {

        "first_name": "Альберт",

        "last_name": "Эйнштейн",

        "patronymic": null,

        "cur_position": "Физик",

        "work_experiences": "3",

        "last_job": "Инвестстрой",

        "interview_status": null,

        "custom_status": "предварительный созвон"

    },

]

'

GET

## http://127.0.0.1:8000/api/vacancies/id/candidates/1/

'

{

    "id": 1,

    "first_name": "Андрей",

    "last_name": "Попов",

    "patronymic": "Иванов",

    "bday": "1989-01-20",

    "age": 34,

    "city": "Реутов",

    "last_job": "Рога и копыта",

    "cur_position": "Дизайнер",

    "salary_expectations": {

        "min": 70000,

        "max": 110000

    },

    "vacancy": 1,

    "phone_number": "+79818245111",

    "email": "sdgfdss@mail.ru",

    "telegram": "@antoob",

    "portfolio": "https://www.geeksforgeeks.org/urlfield-django-models/",

    "resume": "http://127.0.0.1:8000/media/candidates/%D0%9F%D0%BE%D0%BF%D0%BE%D0%B2%D0%90%D0%BD%D0%B4%D1%80%D0%B5%D0%B9/resumes/temp.pdf",

    "photo": "http://127.0.0.1:8000/media/candidates/%D0%9F%D0%BE%D0%BF%D0%BE%D0%B2%D0%90%D0%BD%D0%B4%D1%80%D0%B5%D0%B9/photos/be4d969e-a26c-4ec6-b7fd-cac8044de988.jpg",

    "employment_type": [

        "PR",

        "CH",

        "ST",

        "PO"

    ],

    "schedule_work": [

        "U",

        "P",

        "G"

    ],

    "work_experiences": "2",

    "education": "VS",

    "interview_status": "PS",

    "pub_date": "2023-08-30"

}

'

POST

## http://127.0.0.1:8000/api/vacancies/id/candidates/

'

{   

    "first_name": "Аркадий",

    "last_name": "Резвов",

    "patronymic": "Алексеевич",

    "bday": "1988-01-20",

    "city": "Москва",

    "last_job": "Инвестстрой",

    "cur_position": "Дизайнер",

    "salary_expectations": {

        "min": 80000,

        "max": 90000

    },

    "phone_number": "+79818875111",

    "email": "arfdss@mail.ru",

    "telegram": "@arkadi88",

    "portfolio": "https://www.geeksforgeeks.org/urlfield-django-models/",

    "resume": "data:application/pdf;base64,JVBE...MzMAolJUVPRgo=",

    "photo": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEA...OiLiXH7qWsGjX3P/9k=",

    "employment_type": [

        "PO",

        "CH",

        "PR"

    ],

    "schedule_work": [

        "G"

    ],

    "work_experiences": "3",

    "education": "VS",

    "interview_status": "IHD",

    "custom_status": null,

}

# Смена пароля

PUT
## http://127.0.0.1:8000/api/change-password/

'
{

    "old_password":"sdgdgadgadg",

    "new_password_1":"sdgd1234",

    "new_password_2":"sdgd1234"

}
'