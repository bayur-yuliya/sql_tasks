# Створення першої таблицi
1. Створення перших таблиц та заповнення інформацією

```SQL
CREATE TABLE Departments (
    DEPARTMENT_ID   INT PRIMARY KEY,
    DEPARTMENT_NAME VARCHAR(50) NOT NULL
);

INSERT INTO Departments (DEPARTMENT_ID, DEPARTMENT_NAME) VALUES
(10, 'Sales'),
(20, 'Marketing'),
(30, 'Accounts'),
(40, 'Administration');
```


```SQL
CREATE TABLE Employees (
    LAST_NAME      VARCHAR(50) NOT NULL,
    DEPARTMENT_ID  INT,
    SALARY         DECIMAL(10, 2) NOT NULL,
    
    FOREIGN KEY (DEPARTMENT_ID) REFERENCES Departments(DEPARTMENT_ID)
);

INSERT INTO Employees (LAST_NAME, DEPARTMENT_ID, SALARY) VALUES
('Getz',    10, 3000),
('Davis',   20, 1500),
('King',    20, 2200),
('Davis',   30, 5000),
('Kochhar', NULL, 5000);
```

## Завдання 1: Повторювані рядки

### Завдання:

Необхідно отримати список рядків, що повторюються. Потім видалити рядки, що повторюються, 
залишивши тільки по одному унікальному рядку (залишити тільки найпізніші рядки). По можливості навести кілька варіантів рішень.


### Відповідь:
Отримання списка рядків, що повторюються
```SQL
SELECT
    LAST_NAME,
    COUNT(*) as cnt
FROM Employees
GROUP BY LAST_NAME
HAVING COUNT(*) > 1;
```

1.
Використовюучи rowid для баз данних як Oracle/SQLite
Ми залишаємо рядок з максимальним rowid для кожного імені.
```SQL
DELETE FROM Employees
WHERE rowid NOT IN (
    SELECT MAX(rowid)
    FROM Employees
    GROUP BY LAST_NAME
);
```

2.
Для кожного рядка перевіряється, чи існує рядок з таким же прізвищем, але з більшим rowid. Якщо існує, поточний рядок буде видалено.
```SQL
DELETE FROM Employees
WHERE rowid < (
    SELECT MAX(rowid)
    FROM Employees e2
    WHERE e2.LAST_NAME = Employees.LAST_NAME
);
```


## Завдання 2: Об'єднання

### Завдання:  
- Отримати список усіх працівників, незалежно від того, чи мають вони відповідність відділу у департаменті.  
- Вивести середню зарплату по кожному з відділів.


### Відповідь:
Отримання списка усіх працівників
Цей запит виведе всіх співробітників, включаючи Kochhar, у якого DEPARTMENT_ID = NULL, та підтягне назви відділів там, де вони є.
```SQL
SELECT 
    e.LAST_NAME,
    d.DEPARTMENT_NAME
FROM Employees e
LEFT JOIN Departments d ON e.DEPARTMENT_ID = d.DEPARTMENT_ID;
```

Вивести середню зарплату по кожному з відділів.
```SQL
SELECT
    d.DEPARTMENT_NAME,
    COALESCE(AVG(e.SALARY), 0) AS AVG_SALARY
FROM Departments d
LEFT JOIN Employees e ON d.DEPARTMENT_ID = e.DEPARTMENT_ID
GROUP BY d.DEPARTMENT_ID, d.DEPARTMENT_NAME;
```


## Завдання 3: Мін/Макс зарплата по відділах з умовами

Опис таблиці EMPLOYEES:
    
    EMP_ID NUMBER(4) NOT NULL
    LAST_NAME VARCHAR2(30) NOT NULL
    FIRST_NAME VARCHAR2(30)
    DEPT_ID NUMBER(2)
    JOB_CAT VARCHAR2(30)
    SALARY NUMBER

### Завдання:  
Вивести такі дані:  
- Ідентифікатор відділу  
- Мінімальну зарплату  
- Максимальну зарплату  
  
### Умови:  
- Мінімальна зарплата у відділі менше 5000  
- Максимальна зарплата більше 15000


### Відповідь:
```SQL
SELECT
    dept_id AS "Ідентифікатор відділу",
    MIN(salary) AS "Мінімальна зарплата",
    MAX(salary) AS "Максимальна зарплата"
FROM employees
GROUP BY dept_id
HAVING MIN(salary) < 5000
   AND MAX(salary) > 15000;
```


# Створення другої таблицi
2. Створення других таблиц та заповнення iнформацiею


- Спочатку створюємо таблицю DEPARTMENTS
```SQL
CREATE TABLE departments (
    department_id   NUMBER PRIMARY KEY,
    department_name VARCHAR2(50) NOT NULL
);
```


-- Потім створюємо таблицю EMPLOYEES


```SQL
CREATE TABLE employees (
    employee_id     NUMBER PRIMARY KEY,
    emp_name        VARCHAR2(50) NOT NULL,
    dept_id         NUMBER,
    mgr_id          NUMBER,
    job_id          VARCHAR2(20),
    salary          NUMBER,

    CONSTRAINT fk_emp_dept
        FOREIGN KEY (dept_id)
        REFERENCES departments(department_id),

    CONSTRAINT fk_emp_mgr
        FOREIGN KEY (mgr_id)
        REFERENCES employees(employee_id)
);
```

Заповнення інформацією
```sql
INSERT INTO departments VALUES (10, 'Admin');
INSERT INTO departments VALUES (20, 'Education');
INSERT INTO departments VALUES (30, 'IT');
INSERT INTO departments VALUES (40, 'Human Resources');

INSERT INTO employees VALUES (101, 'Smith', 20, 120, 'SA_REP', 4000);
INSERT INTO employees VALUES (102, 'Martin', 10, 105, 'CLERK', 2500);
INSERT INTO employees VALUES (103, 'Chris', 20, 120, 'IT_ADMIN',4200);
INSERT INTO employees VALUES (104, 'John', 30, 108, 'HR_CLERK',2500);
INSERT INTO employees VALUES (105, 'Diana', 30, 108, 'IT_ADMIN',5000);
INSERT INTO employees VALUES (106, 'Smith', 40, 110, 'AD_ASST', 3000);
INSERT INTO employees VALUES (108, 'Jennifer', 30, 110, 'HR_DIR', 6000);
INSERT INTO employees VALUES (110, 'Bob', 40, NULL,'EX_DIR', 8000);
INSERT INTO employees VALUES (120, 'Ravi', 20, 110, 'SA*DIR', 6500);
```

## Завдання 4: DELETE

### Умова:  
У таблиці EMPLOYEES, EMPLOYEE_ID є первинним ключем. MGR_ID є зовнішнім ключем, що посилається на EMPLOYEE_ID.  
DEPT_ID є зовнішнім ключем на колонку DEPARTMENT_ID таблиці DEPARTMENTS. У таблиці DEPARTMENTS, DEPARTMENT_ID є первинним ключем.  
  
### Питання:  
Що відбудеться при виконанні наступного запиту і чому?  
DELETE FROM departments WHERE department_id = 40;

### Відповідь:
Виникне помилка - запит не виконається, тому що в таблиці EMPLOYEES є 2 працівники, які посилаються на цей відділ через зовнішній ключ DEPT_ID:

- 106 Smith → dept_id = 40
- 110 Bob → dept_id = 40

Оскільки на колонку DEPARTMENT_ID є FOREIGN KEY з таблиці EMPLOYEES, і за 
замовчуванням більшість СУБД використовує обмеження ON DELETE NO ACTION або RESTRICT, 
то система захищає цілісність даних і забороняє видалення батьківського запису, якщо на нього є посилання з дочірньої таблиці.


## Завдання 5:

### Умова:  
У таблиці EMPLOYEES, EMPLOYEE_ID — первинний ключ, MGR_ID — зовнішній ключ на EMPLOYEE_ID, JOB_ID — колонка з обмеженням NOT NULL.  
  
### Питання:  
Що станеться при спробі виконати наступний запит і чому?

```SQL
DELETE employee_id, salary, job_id
FROM employees
WHERE dept_id = 90;
```

### Відповідь:

Синтаксис оператора DELETE не дозволяє вказувати список колонок після ключового слова DELETE.
Правильний синтаксис DELETE такий:

```SQL
DELETE FROM employees 
WHERE dept_id = 90;
```

Також у таблиці employees жодного рядка з dept_id = 90 (є тільки відділи 10, 20, 30, 40).
Тому було б видалено 0 рядків, а саме запит нічого не змінив би.

Колонка job_id має обмеження NOT NULL (як зазначено в умові), але це не впливає на помилку, бо запит не доходить до перевірки обмежень.
