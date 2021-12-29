
# Non-Trivial Steps Identification (Use-Cases)

<!-- 1 -->
- UC1: Initiate the game
  - High level usecase:
    - TUCBW: The player selects the game to start.
    - TUCEW: The player sees the board game displayed on the user screen.
  - Expanded usecases:
    <table>
        <thead>
            <tr>
                <th colspan="2">UC1: Initiate the game</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td colspan="2">
                    Precondition: The system will be in ideal condition waiting for the user selection for the game
                </td>
            </tr>
            <tr>
                <td>
                    Actor: The Player
                </td>
                <td>
                    System: Game App
                </td>
            </tr>
            <tr>
                <td>
                    1. TUCBW: The player selects the game to start.
                </td>
                <td>
                    2. System prompts the user with the form which displays the other parameters required to initiate the game.
                </td>
            </tr>
            <tr>
                <td>
                    3. Player fills in the details (duration, players, etc.) regarding the game
                </td>
                <td>
                    *4. As per the player input the system initiates the board game and displays the board ready for player to play their first move
                </td>
            </tr>
            <tr>
                <td>
                    5. TUCEW: The Player sees the board game displayed on the user screen.
                </td>
                <td>
                    &nbsp; 
                </td>
            </tr>
            <tr>
                <td colspan="2">
                    Postcondition: System will be in the playing mode, taking the input from the playes of the game and simulating the selected board game.
                </td>
            </tr>
        </tbody>
    </table>

<!-- 2 -->
- UC2: Play the game
  - High level usecase:
    - TUCBW: The player or one of the opponent makes a move
    - TUCEW: The player sees end game prompt
  - Expanded usecases:
    <table>
        <thead>
            <tr>
                <th colspan="2">UC2: Play the game</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td colspan="2">
                    Precondition: The system will have details of the player playing the game.
                </td>
            </tr>
            <tr>
                <td>
                    Actor: Player
                </td>
                <td>
                    System: Game App
                </td>
            </tr>
            <tr>
                <td>
                    1. TUCBW The player or one of the opponents makes a move
                </td>
                <td>
                    *2(a). The system will validate the move (TUCCW UC3)(as per game rule), if the rule is invalid then the system will prompt the user to make a legal move.<br><br>*2(b). The system will check if the game has ended (TUCCW UC4)(as per game rule), if the game has ended the system will prompt the winner of the game. If the game continues the next player will make the move and the steps 2(a) and 2(b) will be repeated.
                </td>
            </tr>
            <tr>
                <td>
                    3. TUCEW: The player sees end game prompt 
                </td>
                <td>
                    &nbsp; 
                </td>
            </tr>
        </tbody>
    </table>

<!-- 3 -->
- UC3: Validate the move
  - High level usecase:
    - TUCBW: The player enters the required inputs to make a move.
    - TUCEW: The next player is prompted for the move to make.
  - Expanded usecases:
    <table>
        <thead>
            <tr>
                <th colspan="2">UC3: Validate the move</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>
                    Actor: Player
                </td>
                <td>
                    System: Game App
                </td>
            </tr>
            <tr>
                <td>
                    1. TUCBW The player enters the required inputs to make a move.
                </td>
                <td>
                    * 2. The system will check various conditions to check if the move (piece that is moved, from location, to location) is possible according to specific game logic
                </td>
            </tr>
            <tr>
                <td>
                    3. TUCEW: The next player is prompted for the move to make.
                </td>
                <td>
                    &nbsp; 
                </td>
            </tr>
        </tbody>
    </table>

<!-- 4 -->
- UC4: Check End Game
  - High level usecase:
    - TUCBW: The player enters the required inputs to make a move.
    - TUCEW: If Game ends the results are displayed onto the screen
  - Expanded usecases:
    <table>
        <thead>
            <tr>
                <th colspan="2">UC3: Check End Game</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>
                    Actor: Player
                </td>
                <td>
                    System: Game App
                </td>
            </tr>
            <tr>
                <td>
                    1. TUCBW  The player enters the required inputs to make a move.
                </td>
                <td>
                    * 2. The system will check various conditions to check if the game ends (timer is up, next move not possible) according to specific game logic
                </td>
            </tr>
            <tr>
                <td>
                    3. TUCEW: If Game ends the results are displayed onto the screen
                </td>
                <td>
                    &nbsp; 
                </td>
            </tr>
        </tbody>
    </table>

<!-- 5 -->
- UC5: Undo Move
  - High level usecase:
    - TUCBW: The player clicks undo move option.
    - TUCEW: Player move is undone and player is promted to move again
  - Expanded usecases:
    <table>
        <thead>
            <tr>
                <th colspan="2">UC5: Undo Move</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>
                    Actor: Player
                </td>
                <td>
                    System: Game App
                </td>
            </tr>
            <tr>
                <td>
                    1. TUCBW  The player clicks undo move option.
                </td>
                <td>
                    * 2. The system will restore the previous state of all the game components.
                </td>
            </tr>
            <tr>
                <td>
                    3. TUCEW: Player move is undone and player is promted to move again
                </td>
                <td>
                    &nbsp;
                </td>
            </tr>
        </tbody>
    </table>


# NOTE: The steps starting with the "*" symbol are the non-trivial steps.
