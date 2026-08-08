#include <stdio.h>

int main() {
    int choice;

    printf("====================================\n");
    printf("       SIMPLE SPOTIFY PLAYER\n");
    printf("====================================\n");

    printf("\n1. Show Playlist");
    printf("\n2. Play Song");
    printf("\n3. Add Song");
    printf("\n4. Exit");

    printf("\n\nEnter your choice: ");
    scanf("%d", &choice);

    if (choice == 1) {
        printf("\n========== PLAYLIST ==========\n");
        printf("1. Song 1 - Artist A\n");
        printf("2. Song 2 - Artist B\n");
        printf("3. Song 3 - Artist C\n");
        printf("4. Song 4 - Artist D\n");
    }
    else if (choice == 2) {
        printf("\nNow Playing: Song 1 - Artist A\n");
    }
    else if (choice == 3) {
        printf("\nSong added successfully!\n");
    }
    else if (choice == 4) {
        printf("\nThanks for using Spotify Player!\n");
    }
    else {
        printf("\nInvalid choice!\n");
    }

    return 0;
}
