# Лабораторная работа 5


## тема:Файловый ввод-вывод

### Цель работы:
освоение основных операций файлового ввода-вывода в языке C, включая чтение, запись, копирование, работу со структурами, произвольный доступ и использование временных файлов.

# Задача 1. Чтение и вывод содержимого текстового файла
<img width="755" height="575" alt="image" src="https://github.com/user-attachments/assets/33738878-5afd-40f8-8fad-3b0dc6c121e5" />


## индетификаторы
<img width="743" height="580" alt="image" src="https://github.com/user-attachments/assets/8cf0a3ff-61cc-4098-a9d8-218933ea9020" />

# код
```c
#include <stdio.h>
#include <stdlib.h>

void readAndPrintFile() {
    FILE *fp = fopen("input.txt", "r");
    if (fp == NULL) {
        perror("Ошибка открытия файла");
        exit(EXIT_FAILURE);  // Исправлено: EXT_FAILURE -> EXIT_FAILURE
    }

    char buffer[256];
    while (fgets(buffer, sizeof(buffer), fp) != NULL) {
        printf("%s", buffer);
    }
    fclose(fp);
}

int main(void) {
    readAndPrintFile();
    return 0;
}
```

# результат
<img width="515" height="23" alt="image" src="https://github.com/user-attachments/assets/ca0c9698-d410-4c43-a404-cad2c79593be" />


# Задача 2. Запись пользовательского ввода в текстовый файл

<img width="813" height="836" alt="image" src="https://github.com/user-attachments/assets/68eff154-6470-49f5-832c-6601aa5bb81a" />


## индетификаторы
<img width="842" height="669" alt="image" src="https://github.com/user-attachments/assets/5d9e654c-7504-4312-be7a-25e15d0f2e23" />




# код
```c
#include <stdio.h>
#include <stdlib.h>

void writeUserInputToFile() {
    FILE *fp = fopen("output.txt", "w");
    if (fp == NULL) {
        perror("Ошибка создания файла");
        exit(EXIT_FAILURE);
    }

    char line[256];
    printf("Введите строки текста (для завершения введите пустую строку):\n");
    while (1) {
        fgets(line, sizeof(line), stdin);
        // Если введена пустая строка (только символ новой строки), прекращаем ввод
        if (line[0] == '\n') break;
        fputs(line, fp);
    }
    fclose(fp);
    printf("Данные успешно записаны в output.txt\n");
}

int main(void) {
    writeUserInputToFile();
    return 0;
}
```

# результат
<img width="601" height="99" alt="image" src="https://github.com/user-attachments/assets/34499ec2-7264-4f28-90d3-1e3f4f1fb6f7" />




# Задача 3. Копирование содержимого одного файла в другой

<img width="795" height="909" alt="image" src="https://github.com/user-attachments/assets/c686f617-0d88-4082-ade6-10e2e4584315" />


## индетификаторы
<img width="775" height="784" alt="image" src="https://github.com/user-attachments/assets/63808110-6ac5-4311-85ac-f7ff5b71e400" />




# код
```c
#include <stdio.h>
#include <stdlib.h>

void copyFile(const char *source, const char *destination) {
    FILE *src = fopen(source, "rb");
    if (src == NULL) {
        printf("Файл '%s' не найден!\n", source);
        printf("Создай файл 'source.txt' в этой папке и наполни его текстом\n");
        printf("Или переименуй существующий файл в 'source.txt'\n");
        exit(EXIT_FAILURE);
    }

    FILE *dest = fopen(destination, "wb");
    if (dest == NULL) {
        perror("Ошибка создания файла назначения");
        fclose(src);
        exit(EXIT_FAILURE);
    }

    char buffer[256];
    size_t bytes;
    while ((bytes = fread(buffer, 1, sizeof(buffer), src)) > 0) {
        fwrite(buffer, 1, bytes, dest);
    }

    fclose(src);
    fclose(dest);
}

int main(void) {
    copyFile("source.txt", "destination.txt");
    printf("Файл успешно скопирован!\n");
    return 0;
}
```

# результат
<img width="453" height="103" alt="image" src="https://github.com/user-attachments/assets/9f4a1747-9baa-4c7b-bd31-12a98759f63b" />
<img width="417" height="104" alt="image" src="https://github.com/user-attachments/assets/2c1a1022-498c-49f5-88ad-eb42ff1f2e47" />


# Задача 4. Подсчет строк, слов и символов в текстовом файле

<img width="672" height="760" alt="image" src="https://github.com/user-attachments/assets/3aa9d800-f514-4e75-940b-b56ccae3edcb" />


## индетификаторы
<img width="588" height="712" alt="image" src="https://github.com/user-attachments/assets/b124575c-aae0-4a2c-9887-e553e3b8b1f3" />


# код
```c
#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>

void countFileStats(const char *filename) {
    FILE *fp = fopen(filename, "r");
    if (fp == NULL) {
        perror("Ошибка открытия файла");
        exit(EXIT_FAILURE);
    }

    int lines = 0, words = 0, chars = 0;
    int inWord = 0;
    int ch;

    while ((ch = fgetc(fp)) != EOF) {
        chars++;
        if (ch == '\n')
            lines++;
        if (isspace(ch))
            inWord = 0;
        else if (!inWord) {
            inWord = 1;
            words++;
        }
    }
    
    // Если последняя строка не заканчивается на \n, все равно считаем ее
    if (chars > 0 && ch == EOF) {
        lines++;
    }

    fclose(fp);
    printf("Строк: %d\nСлов: %d\nСимволов: %d\n", lines, words, chars);
}  // 

int main(void) {
    countFileStats("input.txt");
    return 0;
}
```
<img width="251" height="139" alt="image" src="https://github.com/user-attachments/assets/0f58979b-642e-45f9-92d4-766638a281dd" />

# результат
<img width="186" height="77" alt="image" src="https://github.com/user-attachments/assets/db616561-be8d-42dd-92a8-08a0cb276ff5" />



# Задача 5. Запись и чтение структур в бинарном файле
<img width="522" height="822" alt="image" src="https://github.com/user-attachments/assets/b58265d6-e397-4d2f-b1b4-be4db53d821e" />



## индентификаторы

<img width="638" height="833" alt="image" src="https://github.com/user-attachments/assets/8e4176c1-a927-4870-977f-79f411faca19" />



# код
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Student {
    char name[50];
    int age;
    float grade;
};

void writeStudents(const char *filename, struct Student students[], int count) {
    FILE *fp = fopen(filename, "wb");
    if (fp == NULL) {
        perror("Ошибка создания бинарного файла");
        exit(EXIT_FAILURE);
    }
    fwrite(students, sizeof(struct Student), count, fp);
    fclose(fp);
}

void readStudents(const char *filename, struct Student students[], int count) {
    FILE *fp = fopen(filename, "rb");
    if (fp == NULL) {
        perror("Ошибка открытия бинарного файла");
        exit(EXIT_FAILURE);
    }
    fread(students, sizeof(struct Student), count, fp);
    fclose(fp);
}

int main(void) {
    struct Student studentsToWrite[2] = {
        {"Manson", 20, 4.5f},
        {"Herров", 22, 3.8f}
    };
    writeStudents("students.bin", studentsToWrite, 2);

    struct Student studentsRead[2];
    readStudents("students.bin", studentsRead, 2);

    for (int i = 0; i < 2; i++) {
        printf("Студент: %s, Возраст: %d, Оценка: %.2f\n",
            studentsRead[i].name, studentsRead[i].age, studentsRead[i].grade);
    }

    return 0;
}
```

# результат
<img width="534" height="59" alt="image" src="https://github.com/user-attachments/assets/8f172bcb-10b5-4162-94f7-92218b2b1eff" />


# Задача 6. Произвольный доступ к файлу с использованием fseek()

<img width="475" height="874" alt="image" src="https://github.com/user-attachments/assets/a25906bb-8c12-4725-86b4-b60191bae0da" />


## индетификаторы
<img width="594" height="432" alt="image" src="https://github.com/user-attachments/assets/6e06b095-d7cd-420f-8d2f-0354afc8c5df" />


# код
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Student {
    char name[50];
    int age;
    float grade;
};

void updateStudentRecord(const char *filename, int index, struct Student modData) {
    FILE *fp = fopen(filename, "r+b");
    if (fp == NULL) {
        perror("Ошибка открытия файла");
        exit(EXIT_FAILURE);
    }
    fseek(fp, index * sizeof(struct Student), SEEK_SET);
    fwrite(&modData, sizeof(struct Student), 1, fp);
    fclose(fp);
}

void printStudentRecord(const char *filename, int index) {
    FILE *fp = fopen(filename, "rb");
    if (fp == NULL) {
        perror("Ошибка открытия файла");
        exit(EXIT_FAILURE);
    }
    struct Student s;
    fseek(fp, index * sizeof(struct Student), SEEK_SET);
    fread(&s, sizeof(struct Student), 1, fp);
    fclose(fp);
    printf("Обновлённая запись: %s, %d, %.2f\n", s.name, s.age, s.grade);
}

int main(void) {
    struct Student students[3] = {
        {"Ivanov", 20, 4.5f},
        {"Petrov", 22, 3.8f},
        {"Sidorov", 21, 4.2f}
    };
    
    FILE *fp = fopen("students.bin", "wb");
    fwrite(students, sizeof(struct Student), 3, fp);
    fclose(fp);
    
    struct Student updatedStudent = {"Petrov_Updated", 23, 4.9f};
    updateStudentRecord("students.bin", 1, updatedStudent);
    printStudentRecord("students.bin", 1);
    
    return 0;
}
```

# результат
<img width="505" height="29" alt="image" src="https://github.com/user-attachments/assets/63b90431-f96c-45bf-ac70-df1fb81ec492" />


# Задача 7. Использование временного файла (temporary file)

<img width="623" height="687" alt="image" src="https://github.com/user-attachments/assets/d63baf64-b5ab-4db2-b69d-941819388d60" />


## индетификаторы

# код
```c
#include <stdio.h>
#include <stdlib.h>

void tempFileDemo() {
    FILE *fp = tmpfile();
    if (fp == NULL) {
        perror("Ошибка создания временного файла");
        exit(EXIT_FAILURE);
    }

    fprintf(fp, "Строка 1: Пример работы с tmpfile()\n");
    fprintf(fp, "Строка 2: Временный файл будет удален после закрытия\n");

    fseek(fp, 0, SEEK_SET);

    char buffer[256];
    while (fgets(buffer, sizeof(buffer), fp) != NULL) {
        printf("%s", buffer);
    }
    
    fclose(fp);
}

int main(void) {
    tempFileDemo();
    return 0;
}
```

# результат

<img width="682" height="85" alt="image" src="https://github.com/user-attachments/assets/15998f5f-b019-4fe0-8da9-4da501eb3803" />


# автро Григорьев Артём
ПОО


