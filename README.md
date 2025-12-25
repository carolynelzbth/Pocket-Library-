#include <stdio.h>
#include <string.h>

struct Book {
    char title[50];
    char author[50];
    int year;
    int status; // 0 = Available, 1 = Borrowed
    int borrowDay;
    int borrowMonth;
    float rating;
};

struct Book library[100];
int count = 0;
FILE *fp;

/* ---------- FILE PROCESSING ---------- */
void loadFile() {
    fp = fopen("library.txt", "r");
    if (fp == NULL) return;

    while (fscanf(fp, "%[^;];%[^;];%d;%d;%d;%d;%f\n",
           library[count].title,
           library[count].author,
           &library[count].year,
           &library[count].status,
           &library[count].borrowDay,
           &library[count].borrowMonth,
           &library[count].rating) != EOF) {
        count++;
    }
    fclose(fp);
}

void saveFile() {
    fp = fopen("library.txt", "w");
    for (int i = 0; i < count; i++) {
        fprintf(fp, "%s;%s;%d;%d;%d;%d;%.1f\n",
            library[i].title,
            library[i].author,
            library[i].year,
            library[i].status,
            library[i].borrowDay,
            library[i].borrowMonth,
            library[i].rating);
    }
    fclose(fp);
}

/* ---------- BASIC FEATURES ---------- */
void addBook() {
    getchar();
    printf("Title: ");
    fgets(library[count].title, 50, stdin);
    library[count].title[strcspn(library[count].title, "\n")] = '\0';

    printf("Author: ");
    fgets(library[count].author, 50, stdin);
    library[count].author[strcspn(library[count].author, "\n")] = '\0';

    printf("Year: ");
    scanf("%d", &library[count].year);

    printf("Borrowed? (0=No, 1=Yes): ");
    scanf("%d", &library[count].status);

    if (library[count].status == 1) {
        printf("Borrow Day: ");
        scanf("%d", &library[count].borrowDay);
        printf("Borrow Month: ");
        scanf("%d", &library[count].borrowMonth);
    } else {
        library[count].borrowDay = 0;
        library[count].borrowMonth = 0;
    }

    library[count].rating = 0.0;
    count++;
    saveFile();
    printf("Book added!\n");
}

void viewBooks() {
    if (count == 0) {
        printf("No books.\n");
        return;
    }

    for (int i = 0; i < count; i++) {
        printf("%d. %s | %s | %d | %s | Rating: %.1f\n",
            i + 1,
            library[i].title,
            library[i].author,
            library[i].year,
            library[i].status ? "Borrowed" : "Available",
            library[i].rating);
    }
}

/* ---------- UPDATE (WITH RETURN) ---------- */
int updateBook() {
    viewBooks();
    printf("Choose book number: ");
    int n;
    scanf("%d", &n);
    n--;

    if (n < 0 || n >= count) {
        printf("Invalid.\n");
        return 0;
    }

    printf("1.Title  2.Author  3.Year  4.Status\nChoose: ");
    int c;
    scanf("%d", &c);
    getchar();

    switch (c) {
        case 1:
            fgets(library[n].title, 50, stdin);
            library[n].title[strcspn(library[n].title, "\n")] = '\0';
            break;
        case 2:
            fgets(library[n].author, 50, stdin);
            library[n].author[strcspn(library[n].author, "\n")] = '\0';
            break;
        case 3:
            scanf("%d", &library[n].year);
            break;
        case 4:
            scanf("%d", &library[n].status);
            break;
        default:
            return 0;
    }

    saveFile();
    return 1;
}

void deleteBook() {
    viewBooks();
    printf("Delete book number: ");
    int n;
    scanf("%d", &n);
    n--;

    if (n < 0 || n >= count) return;

    for (int i = n; i < count - 1; i++)
        library[i] = library[i + 1];

    count--;
    saveFile();
    printf("Book deleted.\n");
}

/* ---------- SEARCH ---------- */
int linearSearch(char target[]) {
    for (int i = 0; i < count; i++)
        if (strcmp(library[i].title, target) == 0)
            return i;
    return -1;
}

/* ---------- SORT ---------- */
void bubbleSort() {
    for (int i = 0; i < count - 1; i++)
        for (int j = 0; j < count - i - 1; j++)
            if (strcmp(library[j].title, library[j + 1].title) > 0) {
                struct Book t = library[j];
                library[j] = library[j + 1];
                library[j + 1] = t;
            }
    saveFile();
}

void selectionSort() {
    for (int i = 0; i < count - 1; i++) {
        int min = i;
        for (int j = i + 1; j < count; j++)
            if (library[j].year < library[min].year)
                min = j;

        struct Book t = library[i];
        library[i] = library[min];
        library[min] = t;
    }
    saveFile();
}

/* ---------- RATING ---------- */
void giveRating() {
    viewBooks();
    printf("Choose book: ");
    int n;
    scanf("%d", &n);
    n--;

    printf("Rating (0-5): ");
    scanf("%f", &library[n].rating);
    saveFile();
}

/* ---------- FINE ---------- */
void checkFine() {
    int rDay, rMonth;
    printf("Return day: ");
    scanf("%d", &rDay);
    printf("Return month: ");
    scanf("%d", &rMonth);

    int borrow = library[0].borrowDay + library[0].borrowMonth * 30;
    int ret = rDay + rMonth * 30;
    int late = ret - (borrow + 7);

    if (late > 0)
        printf("Late %d days | Fine: Rp %d\n", late, late * 50000);
    else
        printf("Returned on time.\n");
}

/* ---------- MAIN ---------- */
int main() {
    loadFile();
    int choice;

    do {
        printf("\n=== Pocket Library ===\n");
        printf("1.Add\n2.View\n3.Update\n4.Delete\n5.Search\n6.Sort Title\n7.Sort Year\n8.Rating\n9.Fine\n10.Exit\nChoose: ");
        scanf("%d", &choice);

        if (choice == 1) addBook();
        else if (choice == 2) viewBooks();
        else if (choice == 3) updateBook();
        else if (choice == 4) deleteBook();
        else if (choice == 5) {
            char t[50];
            getchar();
            fgets(t, 50, stdin);
            t[strcspn(t, "\n")] = '\0';
            printf(linearSearch(t) == -1 ? "Not found\n" : "Found\n");
        }
        else if (choice == 6) bubbleSort();
        else if (choice == 7) selectionSort();
        else if (choice == 8) giveRating();
        else if (choice == 9) checkFine();

    } while (choice != 10);

    return 0;
}
