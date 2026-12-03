# COMP 3350 Sudoku Legacy Report

My forked Github repository : https://github.com/VanshR04/sudoku-desktop-game

## 1. Getting the System Running

I used Windows 11 and VS Code. I installed Oracle JDK 21.0.13.1 and downloaded the Apache Maven 3.10.2 binary ZIP. I set `JAVA_HOME` to the JDK folder and added Maven's `bin` folder to `Path`. I opened a new Command Prompt and ran `java -version` and `mvn -version` to check that Maven was using Java 21.

I checked the README for the build steps and ran `mvn install` from the project folder. The build failed in the `JdbcDao` module.

<img src="image.png" alt="Error from the first Maven build" width="480">

I read the compiler errors and saw `VERSION_3_21` in the error. I checked the root `pom.xml` and saw that the project used jOOQ 3.19.9. The generator under `build` in `JdbcDao/pom.xml` had no version set. I set it to 3.19.9 so it matched the library, then ran `mvn clean install` to rebuild with fresh generated files.

I also had to fix a resource issue in the JDBC tests, which I explain in Section 4. After the build passed, I launched the app from the project folder with `mvn javafx:run -pl View`. The screenshots below show the build and the app running.

<img src="image-1.png" alt="Screenshot taken after fixing the jOOQ version" width="560">

<img src="image-2.png" alt="Second screenshot taken after fixing the jOOQ version" width="560">

## 2. Understanding the System

This app lets the user play Sudoku on their computer. The goal is to fill the empty squares so that each row, column, and 3×3 box has the numbers 1 to 9 once each.

To start a game, choose a difficulty level and click **New Game**. Then enter numbers in the empty squares. You can save your progress to a file or a database and load it later to keep playing. You can also switch between English and Polish.

I changed the main menu heading from **Sudoku Main Menu** to **Vansh's Sudoku Game**.

<img src="image-5.png" alt="Main menu showing the heading Vansh's Sudoku Game" width="480">

## 3. Architecture Exploration and Reflection

I see an MVC (Model–View–Controller) approach in this project. The code is split into folders, and each part has a different job.

- **Model** — `SudokuBoard.java` holds the board, and `BacktrackingSudokuSolver.java` fills it using Sudoku rules.
- **View** — `MainMenu.fxml` and `SudokuGame.fxml` define what the screens look like.
- **Controller** — `MainMenuController.java` and `GameController.java` handle actions like starting, loading, and saving a game. Both controllers live in the `View` module.
- **Storage** — `Dao` handles saving and loading from files, and `JdbcDao` handles saving and loading from SQLite.

The screen and game logic are mostly separate. For example, when a new game starts, `GameController` calls `SudokuBoard.solveGame()`. The board uses the solver to fill the grid, and the controller sets up the screen. This makes it easier to test the solver without opening the app.

One example of tight coupling is in `MainMenuController`. It builds the path to `JdbcDao/sudoku.db` and checks that the storage object is a `JdbcSudokuBoardDao`. If the database moves or the app uses a different storage class, the menu code may need to change too.

`BacktrackingSudokuSolver` is a good example of strong cohesion. Its methods work together to fill the board and check whether each number can go in a square. Keeping that work in one class makes the solver easier to understand and change.

## 4. Testing and Build State

### Existing tests

The project already had JUnit tests in three modules.

- `Model/src/test/java` tests the board, the solver, and the rules for checking numbers.
- `Dao/src/test/java` tests saving a board to a file and reading it back.
- `JdbcDao/src/test/java` tests saving and loading boards with SQLite, listing saved games, and handling errors.

When I ran `mvn test`, two JDBC tests failed because Java could not find the files that contain the error messages.

<img src="image-3.png" alt="Maven output showing the two JDBC test failures" width="480">

I added this block to `JdbcDao/pom.xml` so Maven would copy those files into the build output. Java could then find the messages and throw the exceptions the tests expected.

```xml
<resources>
    <resource>
        <directory>src/main/resources</directory>
    </resource>
</resources>
```

The tests passed after this change.

<img src="image-4.png" alt="Maven output showing the tests passed" width="480">

### My new test

The new JUnit test checks that `setField(2, 5, 7)` puts 7 in column 2, row 5. It also checks that the square with the row and column swapped stays empty. I chose this case because it is easy to mix up the order of the two numbers (row and column).

This is a unit test because it checks the board in memory without opening the app or using a file or database. It is in `Model/src/test/java/models/SudokuBoardTest.java`. The game code already gave the test access to the board, so no refactoring was needed.

I ran the new test on its own, and it passed.

<img src="image-6.png" alt="Maven output showing the new unit test passed" width="480">

I did not find any UI tests. Adding one could check that when I select a square and type a number, the number appears in that square. This would help catch bugs after changing the game screen.

## 5. Identifying a Maintenance Opportunity

The app uses `../JdbcDao/sudoku.db` to find its database. This path depends on the folder where the app starts. If the app starts from a different folder, it may fail to find the saved games.

`MainMenuController.java` uses this path to list and load saved games. `SaveSudokuBoardToDatabaseStrategy.java` uses the same path to save games. If someone changes the path in only one place, the app could save a game to one database and look for it in another.

I would give both classes the database path from one place when the app starts. That would be the seam, because a test could supply a temporary database path. I would then save a board, check that its name appears in the list, and load it to check that its numbers are still correct.

## 6. Overall Maintainability Assessment

I think the project has a solid structure. The board, the screens, and the storage code are split into different modules. Once I knew where to look, I could change the menu heading in a language file and add a board test in the Model module. Those two tasks were simple because the code for each was easy to find.

The original project does not appear to be actively maintained. The original commits in my local copy go back to June 2024, and the owner archived the GitHub repository on April 7, 2026.

I saw some technical debt during setup. The jOOQ generator in `JdbcDao/pom.xml` did not have a version set in the build section. It generated code that the project's jOOQ library could not compile. Pinning the generator to the same version made that part of the build more predictable. I also found the same database path in the menu and save code. A developer changing that path would need to find and update every copy.

The code follows some SOLID principles. For example, `BacktrackingSudokuSolver` has one main job: fill the board using Sudoku rules. That is an example of the single responsibility principle. The `SudokuBoard` constructor also takes a `SudokuSolver` interface, which supports dependency inversion. A caller can give the board a different solver. One exception is `SudokuBoard.clone()`, which creates a `BacktrackingSudokuSolver` directly. A cloned board would use that solver even if the original used a different one.

I see the open-closed principle in how the game saves. Saving to a file and saving to the database each have their own class. Both use the same `saveSudokuGame()` method in `GameController`. If I wanted to add another way to save, I could make a new class and connect it to a button. The shared save method could stay the same.

I think small changes would be manageable over time. I could test changes to the game rules in the Model module without opening the JavaFX app. Changes to database storage would take more care. `MainMenuController` checks for a specific DAO class, and the save and load code both need to agree on where the database lives. I would use the existing JUnit tests as a starting point and add a test that saves, lists, and loads a game before changing the database setup.

I would improve the project in small steps. I would start by keeping the build versions consistent and putting the database path in one place. I would then check that old saved games still load and that new games can be saved. The existing split between the model, the screen, and storage gives each change a clear and separate place to start. A major refactor would make it harder to tell which change caused a problem if the app stopped working.

I would also put `MainMenuController` and `GameController` in their own `controller` package inside the `View` module. This would make it easier to find the code that handles clicks and other actions. After moving the classes, I would run the game to check that it still works.
