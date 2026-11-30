~~~
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <locale.h>
#include <math.h>
#define SIZE 5

typedef struct {
    char name[50];
    char brand[50];
    char type[30];
    int year;
    double price;
    int warranty;
} Device_t;

int check_device(Device_t d, double max_price);
Device_t input_device(int number);
Device_t most_expensive(Device_t current, Device_t best);
int writefile(char* fname, Device_t* devices, int size);

int main() {
    setlocale(LC_CTYPE, "RUS");

    Device_t devices[SIZE];
    double max_price_limit;
    Device_t best_device;
    int found_any = 0;
    best_device.price = 0.0;

    for (int i = 0; i < SIZE; i++) {
        devices[i] = input_device(i + 1);
    }

    if (writefile("devices.txt", devices, SIZE) == 1) {
        printf("\nДанные успешно записаны в файл devices.txt!\n");
    }
    printf("\nВведите предельную цену для отбора: ");
    scanf("%lf", &max_price_limit);
    printf("\n=== РЕЗУЛЬТАТЫ ОТБОРА ===\n");
    for (int i = 0; i < SIZE; i++) {
        if (check_device(devices[i], max_price_limit) == 1) {
            best_device = most_expensive(devices[i], best_device);
            printf("Устройство %d подходит: %s, Цена: %.2f, Гарантия: %d мес.\n",
                i + 1, devices[i].name, devices[i].price, devices[i].warranty);
            found_any = 1;
        }
    }
    printf("\n=== САМОЕ ДОРОГОЕ УСТРОЙСТВО ИЗ ПОДХОДЯЩИХ ===\n");
    if (found_any == 1) {
        printf("Название: %s, Производитель: %s, Цена: %.2f, Гарантия: %d мес.\n",
            best_device.name, best_device.brand, best_device.price, best_device.warranty);
    }
    else {
        printf("Нет устройств, удовлетворяющих критериям.\n");
    }

    return 0;
}

int writefile(char* fname, Device_t* devices, int size) {
    FILE* out;
    if ((out = fopen(fname, "wt")) == NULL) {
        printf("Ошибка открытия файла для записи\n");
        return 0;
    }

    for (int i = 0; i < size; i++) { // цикл по всем записям
        fprintf(out, " Название:%20s ; Бренд:%20s ; Тип:%15s ; Год:%4d ; Цена:%.2lf ; Гарантия:%d\n",
            devices[i].name,
            devices[i].brand,
            devices[i].type,
            devices[i].year,
            devices[i].price,
            devices[i].warranty);
    }

    fclose(out);
    return 1;
}

Device_t input_device(int number) {
    Device_t d;
    printf("\n--- Ввод устройства №%d (без пробелов, используйте '_') ---\n", number);
    printf("Название: "); scanf("%s", d.name);
    printf("Производитель: "); scanf("%s", d.brand);
    printf("Тип устройства: "); scanf("%s", d.type);
    printf("Год выпуска: "); scanf("%d", &d.year);
    printf("Цена: "); scanf("%lf", &d.price);
    printf("Гарантийный срок (в месяцах): "); scanf("%d", &d.warranty);
    return d;
}

int check_device(Device_t d, double max_price) {
    if (d.price <= max_price && d.warranty >= 24) {
        return 1;
    }
    return 0;
}

Device_t most_expensive(Device_t current, Device_t best) {
    if (current.price > best.price) {
        return current;
    }
    return best;
}
~~~
