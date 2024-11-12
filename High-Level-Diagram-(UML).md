
![UML diagram](https://github.com/user-attachments/assets/b4bd7478-cd29-42db-98cb-3f012df02ac9)

# Class Descriptions
## Player Interface:
Provides the basic actions any player can perform, like hitting, standing, placing a bet, receiving a card, getting the hand total, and calculating winnings.
## Dealer:
Implements Player but has additional responsibilities, including managing the deck, dealing initial cards to players, deciding moves (according to Blackjack rules), and calculating payouts for each player at the end of a round.
## Player:
Has a list of cards (hand), coins for betting, and implements methods to interact with the dealer and manage their game status. They can call hit or stand based on their strategy.
## Game:
Oversees the flow of the game. It initializes the dealer and players, starts the game, monitors player actions, and manages the end of each round.
## Deck:
Contains a list of Card objects, can shuffle the deck, and provide cards to the dealer as requested.
## Card:
Represents an individual card in the deck with attributes such as suit and value.
# Interactions
The Game class initializes a game by creating instances of Dealer, Deck, and multiple Player objects.

The Dealer handles initial card dealing to each player and itself, monitors player actions (hit, stand), and controls the flow of the game.

Players decide whether to hit or stand based on the cards they receive and their current hand total.

Deck provides cards to the dealer and players throughout the game.