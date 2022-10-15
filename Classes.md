```mermaid
classDiagram
  Bot "1" --> "0..*" Participant: can be
  Participant "2" --> "1" Game: takes part
  State o-- Game
  Bot: id
  CodeVersion o-- Bot

Game: id
Game: status

CodeVersion: str code


  class Participant {
Bot bot_id
Game game_id
side
result
}

class State {
board
next_side
}
```