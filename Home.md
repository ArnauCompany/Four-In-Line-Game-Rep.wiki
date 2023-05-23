Welcome to the Four-In-Line Rep wiki!

The Four-In-Line Game was originally created as a final assignment for an academic subject of the Biomedical Engineering Degree at UPF. It was developed to showcase the practical application of programming and problem-solving skills.

This project demonstrates the ability to create an interactive and engaging game that challenges players' strategic thinking. While the current version of the game offers an enjoyable experience we believe that by integrating AI into the Four-In-Line Game, we can create a more dynamic and challenging environment. An AI opponent can be designed to analyse the game state, make informed decisions, and adapt its strategy based on the player's moves. This would not only provide a more engaging experience but also offer opportunities for players to learn and improve their skills.

We are open to all kinds of advice and suggestions regarding the implementation of AI in the game. If you have expertise in AI algorithms, game development, or any related field, we welcome your insights and recommendations. Your contributions can help shape the future of the Four-In-Line Game and make it a more sophisticated and compelling experience.

Here you can find a brief insight of the logic principles:

1. The matxbuida() function initializes an empty matrix of size 6x7.
2. The taulell() function displays the current state of the matrix in a visual format.
3. The jugador1() function prompts player 1 to choose a column and places their marker ('X') in the lowest empty row of the selected column.
4. The jugador2() function randomly selects a column for player 2 and places their marker ('O') in the lowest empty row of the chosen column.
5. The has_guanyat_files(), has_guanyat_cols(), has_guanyat_diag1(), and has_guanyat_diag2() functions check the matrix for four equivalent positions in rows, columns, and diagonals in both directions, respectively.
6. The main() function implements the game logic by alternating between player 1 and player 2 turns, displaying the modified matrix after each move, and checking for a winning condition.
7. The game continues until either player achieves a winning position or the grid is completely filled without a winner.