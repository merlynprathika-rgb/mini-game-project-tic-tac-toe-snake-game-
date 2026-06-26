#include <iostream>
using namespace std;

char board[3][3];

// Function to initialize board
void initializeBoard()
{
    char value = '1';

    for(int i = 0; i < 3; i++)
    {
        for(int j = 0; j < 3; j++)
        {
            board[i][j] = value++;
        }
    }
}

// Function to display board
void displayBoard()
{
    cout << "\n";
    cout << "     |     |     \n";
    cout << "  " << board[0][0] << "  |  " << board[0][1] << "  |  " << board[0][2] << endl;
    cout << "_____|_____|_____\n";
    cout << "     |     |     \n";
    cout << "  " << board[1][0] << "  |  " << board[1][1] << "  |  " << board[1][2] << endl;
    cout << "_____|_____|_____\n";
    cout << "     |     |     \n";
    cout << "  " << board[2][0] << "  |  " << board[2][1] << "  |  " << board[2][2] << endl;
    cout << "     |     |     \n";
}

// Function to check winner
bool checkWinner(char player)
{
    // Rows
    for(int i = 0; i < 3; i++)
    {
        if(board[i][0] == player &&
           board[i][1] == player &&
           board[i][2] == player)
            return true;
    }

    // Columns
    for(int i = 0; i < 3; i++)
    {
        if(board[0][i] == player &&
           board[1][i] == player &&
           board[2][i] == player)
            return true;
    }

    // Diagonals
    if(board[0][0] == player &&
       board[1][1] == player &&
       board[2][2] == player)
        return true;

    if(board[0][2] == player &&
       board[1][1] == player &&
       board[2][0] == player)
        return true;

    return false;
}

// Function to check draw
bool checkDraw()
{
    for(int i=0;i<3;i++)
    {
        for(int j=0;j<3;j++)
        {
            if(board[i][j] != 'X' && board[i][j] != 'O')
                return false;
        }
    }

    return true;
}

// Main game function
void playGame()
{
    initializeBoard();

    char player = 'X';
    int choice;
    int row, col;

    while(true)
    {
        displayBoard();

        cout << "\nPlayer " << player << " enter position (1-9): ";
        cin >> choice;

        if(choice < 1 || choice > 9)
        {
            cout << "Invalid choice!\n";
            continue;
        }

        row = (choice-1)/3;
        col = (choice-1)%3;

        if(board[row][col]=='X' || board[row][col]=='O')
        {
            cout << "Position already filled!\n";
            continue;
        }

        board[row][col] = player;


        if(checkWinner(player))
        {
            displayBoard();
            cout << "\nPlayer " << player << " wins!\n";
            break;
        }


        if(checkDraw())
        {
            displayBoard();
            cout << "\nGame Draw!\n";
            break;
        }


        if(player=='X')
            player='O';
        else
            player='X';
    }
}


// Main function
int main()
{
    char again;

    do
    {
        cout << "\n===== TIC TAC TOE GAME =====\n";

        playGame();

        cout << "\nDo you want to play again? (Y/N): ";
        cin >> again;

    }while(again=='Y' || again=='y');


    cout << "\nThanks for playing!\n";

    return 0;
}
