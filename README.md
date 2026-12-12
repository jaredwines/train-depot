# Train Depot

Train Depot is a Java Swing quiz game based on Blizzard Entertainment trivia. Players progress through five train carts by choosing the correct colored wire using a Blizzard-related hint.

## Repository Structure

| Source | Responsibility |
| --- | --- |
| [`src/TrainDepot.java`](src/TrainDepot.java) | Game window, hints, wire choices, story, and win/loss logic |
| [`src/TrainDepotImage.java`](src/TrainDepotImage.java) | Loads and displays the train image |
| [`resources/images/wow-train.png`](resources/images/wow-train.png) | Train artwork used by the application |
| [`LICENSE`](LICENSE) | MIT license |

## Installation

A Java Development Kit (JDK) and a graphical desktop environment are required. From the repository root, the source files can be compiled and launched with:

```sh
javac src/TrainDepot.java src/TrainDepotImage.java
java -cp src TrainDepot
```

The legacy image loader uses a hard-coded path that may not resolve to the bundled image on modern systems. The source is unchanged.

## Usage

- Read the hint and select one of the five colored wire buttons.
- A correct choice advances to the next cart; an incorrect choice reduces the remaining chances.
- The implementation starts each of the five carts with 5, 4, 3, 2, and 1 chances, respectively.
- Complete all five carts to win. Exhausting the chances on a cart ends the game.

## Screenshot

![Train Depot game screenshot](https://gdurl.com/DzO8)

The original screenshot reference is retained; its external availability could not be verified during this documentation review.

## Validation Status

The game rules and file structure were reviewed against the Java source. The build commands and graphical application were not executed as part of this README update; current runtime compatibility and image loading remain unverified.

## License

Distributed under the [MIT License](LICENSE).
