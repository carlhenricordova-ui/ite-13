#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <limits.h>

#define TEXT_SIZE 100

/* Mangayo og number tapos susihon dayon kung naa bay gitugot nga range. */int readInt(const char *prompt, int min, int max) {
    int value, result, ch;

    while (1) {
        printf("%s", prompt);
        result = scanf("%d", &value);

        /* limpyuhan ang mga nabiling input para limpyo ang sunod nga basahunon. */
        while ((ch = getchar()) != '\n' && ch != EOF) {
            /* Wala nay buhaton drea; limpyuhan lang sa input line. */
        }

        if (result == 1 && value >= min && value <= max) {
            return value;
        }

        printf("Mali nga input. sudlan dayon og number gikan sa %d hangtod %d.\n",
               min, max);
    }}
/* Basahon dayon ang text tapos ilisan ang | kay mao na ang separator sa text files. */void readText(const char *prompt, char text[], int size) {
    size_t i;

    while (1) {
        printf("%s", prompt);

        if (fgets(text, size, stdin) == NULL) {
            printf("\nWalay input. Ma stop ang program.\n");
            exit(1);
        }

        text[strcspn(text, "\r\n")] = '\0';

        if (text[0] == '\0') {
            printf("Dili puwede nga walay sulod ang tubag.\n");
            continue;
        }

        for (i = 0; text[i] != '\0'; i++) {
            if (text[i] == '|') {
                text[i] = '/';
            }
        }

        return;
    }}
/* Tan awon kung naa na ba sa items.txt ang item number. */int itemExists(int itemNumber) {
    FILE *file = fopen("items.txt", "r");
    char line[300];
    int id, total, current;
    char description[TEXT_SIZE];

    if (file == NULL) {
        return 0;
    }

    while (fgets(line, sizeof(line), file) != NULL) {
        if (sscanf(line, "%d|%99[^|]|%d|%d",
                   &id, description, &total, &current) == 4 &&
            id == itemNumber) {
            fclose(file);
            return 1;
        }
    }

    fclose(file);
    return 0;}
int main(void) {
    FILE *itemsFile;
    FILE *officesFile;
    int itemNumber, totalCount, currentCount;
    int officeCount, i, employees;
    char description[TEXT_SIZE];
    char officeId[40];
    char officeDescription[TEXT_SIZE];

    /* Basahon ang item number og likayan ang mga duplicate nga number. */
    itemNumber = readInt("Item number: ", 1, INT_MAX);

    if (itemExists(itemNumber)) {
        printf("Naa na sa inventory ang maong item number.\n");
        return 1;
    }

    readText("Item description: ", description, TEXT_SIZE);
    totalCount = readInt("Total count: ", 0, INT_MAX);
    currentCount = readInt("Current count: ", 0, totalCount);

    /* Idugang ang item sa items.txt. Ang | maoy nagbulag sa mga field. */
    itemsFile = fopen("items.txt", "a");
    if (itemsFile == NULL) {
        printf("Dili maabrihan ang items.txt.\n");
        return 1;
    }

    fprintf(itemsFile, "%d|%s|%d|%d\n",
            itemNumber, description, totalCount, currentCount);
    fclose(itemsFile);

    /* Pangayoa kung pila ka office record ang irekord para ana nga item. */
    officeCount = readInt("Pila ka opisina ang nag gamit sa item? ",
                          0, 50);

    officesFile = fopen("office_users.txt", "a");
    if (officesFile == NULL) {
        printf("Na save ang item, para dili maabrihan ang office_users.txt.\n");
        return 1;
    }

    for (i = 0; i < officeCount; i++) {
        printf("\nOffice record %d\n", i + 1);

        readText("Office ID (pananglitan office_001): ",
                 officeId, sizeof(officeId));
        readText("Office description: ",
                 officeDescription, TEXT_SIZE);
        employees = readInt("Kadaghanon sa empleyado: ", 0, INT_MAX);

        /* Irekord ang item number para mahibal an kung unsang item na naka connect. */
        fprintf(officesFile, "%d|%s|%s|%d\n",
                itemNumber, officeId, officeDescription, employees);
    }

    fclose(officesFile);

    printf("\nnahuman na na save ang item ug office records.\n");
    return 0;
    }
