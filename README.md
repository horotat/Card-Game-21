# I Learn Better Alone! Collaborative and Individual Word Learning With a Child and Adult Robot

If you have problems running the program on Furhat, please ask in the [discussions](https://github.com/horotat/Card-Game-21/discussions). Also if you find bugs or problems please open an [issue ticket](https://github.com/horotat/Card-Game-21/issues) for it.


## How the interaction works

These diagrams are drawn from the code in [`src/main/kotlin/furhatos/app/cardgame`](src/main/kotlin/furhatos/app/cardgame). Names in `code style` are the states in the [`flow`](src/main/kotlin/furhatos/app/cardgame/flow) folder.

### One round of the game

```mermaid
sequenceDiagram
    actor L as Learner(s)
    participant T as Touchscreen
    participant R as Furhat robot
    actor O as Experimenter

    R->>L: Asks for the next step of the story
    L->>R: Read the story card aloud
    O->>R: Presses "Deal cards"
    R->>T: Deals five shuffled word cards
    R->>L: Explains the goal and reads the words aloud
    Note over L,R: The 180-second timer starts
    loop Until time is up
        L->>T: Move the cards
        T->>R: Reports the new order
        L->>R: Talk, ask about words, ask for opinions
        R->>L: Answers, gives opinions, asks questions
    end
    R->>L: Plays an alarm and says time is up
    R->>T: Marks which cards are in the right place
    R->>L: Comments on the score
    R->>T: Reveals the pictures and the reference order
    R->>L: May comment on an opinion it gave earlier
```

### The whole session

```mermaid
flowchart TD
    A["Robot sleeps<br/><code>Sleeping</code>"] -->|"Learner taps the screen"| B["Wakes up and greets<br/><code>Greeting</code>"]
    B --> C["Asks each learner's name<br/><code>AskName</code>"]
    C --> D["Waits for the experimenter<br/><code>WaitState</code>"]
    D -->|"Practice: Animal speed"| G
    D -->|"Trip or Alien story"| E{"Decks left?<br/><code>SelectDeck</code>"}
    E -->|"No"| D
    E -->|"Yes"| F["Learners read the story card<br/><code>WaitForInstructions</code>"]
    F -->|"Experimenter deals the cards"| G["Explains the goal and reads the words<br/><code>SetupGame</code>"]
    G --> H["Asks where to start<br/><code>StartDiscussing</code>"]
    H --> I["Discuss and sort, 180 seconds<br/><code>Discussing</code>"]
    I -->|"Time is up, learners are done<br/>or experimenter ends the round"| J["Alarm<br/><code>TimeIsUp</code>"]
    J --> K["Marks the correct positions<br/><code>CheckSolution</code>"]
    K --> L["Comments on the score, reveals the solution<br/><code>CommentScore</code>"]
    L --> M["Looks back at its own opinions<br/><code>CommentSolution</code>"]
    M --> E
```

Each story has three decks. The experimenter can also start a story from its second or third deck, or reset the game at any time.

### Inside the discussion

```mermaid
flowchart TD
    A(["Robot listens<br/><code>Discussing</code>"])

    A -->|"Learner speaks"| B{"Looking at the robot<br/>and cards still?"}
    B -->|"No"| C["Keeps the response for later<br/>and goes on listening"]
    C -->|"Learner looks at the robot<br/>or the cards settle"| D
    B -->|"Yes"| D{"What did they say?"}

    D -->|"Question about a word"| E["Defines it, gives an example<br/>or pronounces it"]
    D -->|"Question or claim about the order"| F["Gives its opinion<br/><code>ExpressOpinion</code>, <code>CompareCards</code>,<br/><code>ExpressExtreme</code>"]
    D -->|"Why?"| G["Gives its reason<br/><code>MotivateOpinion</code>"]
    D -->|"What do you think?"| I
    D -->|"We are done"| H{"20 seconds<br/>or less left?"}
    D -->|"Something else"| O{"Cards just reordered?"}

    H -->|"No"| P["Suggests trying a bit more"]
    H -->|"Yes"| Z(["<code>TimeIsUp</code>"])

    O -->|"Yes"| K
    O -->|"No, long utterance"| I
    O -->|"No, short utterance"| Q["Goes on listening"]

    A -->|"8 seconds of silence"| J{"Cards moving?"}
    J -->|"Yes"| Q
    J -->|"No"| I["Takes the initiative<br/><code>TakeInitiative</code>"]

    A -->|"New card order,<br/>nobody speaking"| K["Says if the order got better or worse<br/><code>CommentReordered</code>"]
    A -->|"180 seconds passed"| Z

    F -->|"Confident"| M["May ask if they agree<br/><code>SeekAgreement</code>"]
    F -->|"Not confident"| N["May ask what they think<br/><code>RequestOpinion</code>"]
```

After each of these turns, the robot goes back to listening, until the time is up.

When the robot takes the initiative, it uses the first of these that applies:

1. Ask about the meaning of a card the learner just mentioned, or give an opinion on it.
2. Remind the learners that they can move the cards, or ask it about them.
3. Ask whether they know the meaning of a card in focus.
4. Make a remark or give a strong opinion about a card in focus.
5. Bring up a comparison it is unsure about and ask what they think.
6. Say it has no more ideas, and sometimes ask an open question.

When two learners play, some of the robot's questions go to the one who has responded less, if the difference is more than one response.

## Cite

### ACM Reference Format
> Alireza M. Kamelabad and Gabriel Skantze. 2023. I Learn Better Alone!
> Collaborative and Individual Word Learning With a Child and Adult Robot.
> In Proceedings of the 2023 ACM/IEEE International Conference on Human-
> Robot Interaction (HRI ’23), March 13–16, 2023, Stockholm, Sweden. ACM,
> New York, NY, USA, 10 pages. https://doi.org/10.1145/3568162.3577004

### `bibtex`
```{bibtex}
@inproceedings{kamelabad2023,
  title={I Learn Better Alone! Collaborative and Individual Word Learning With a Child and Adult Robot},
  author={Alireza M. Kamelabad and Gabriel Skantze},
  booktitle={Proceedings of the 2023 ACM/IEEE International Conference on Human-Robot Interaction},
  year={2023},
  address={Stockholm, Sweden},
  publisher={ACM},
  pages={10.},
  doi={10.1145/3568162.3577004},
  url={https://doi.org/10.1145/3568162.3577004}
}
```
