# Epidemic Help

## Disclaimer

**Epidemic** is an application developed for personal use, as a predictive tool when playing the Pandemic and Pandemic Legacy family of board games, and as a way of learning Python GUI development with the [Tkinter library](https://docs.python.org/3/library/tkinter.html). The author is not responsible for any malfunction or other calamity which could result from the use of this application.

**Epidemic** is in no way affiliated with the authors or publishers of **Pandemic**. All trademarks are the property of their respective owners.

This help file is not a substitute for [the official Pandemic rules](https://www.zmangames.com/en/products/pandemic/), it only explains how to use the application.

# Installation

## macOS

The zip file containing the application can be downloaded from the dist folder. The application doesn't require any installation and can be run from any folder. It doesn't create preferences or any other external file.

## Windows or Linux

The application was packaged as a macOS executable using [py2app](https://py2app.readthedocs.io/en/latest/). Although it hasn't been tested, the source code (available from the Code tab above) should run on a Windows or Linux machine from a Python 3 command line. The only files needed are the three .py files and the img folder.

* Select Download ZIP and save the GitHub repository to your hard drive.
* Delete the dist folder which contains the macOS application.
* Execute the following command in a terminal window:
`python3 pandemic.py`

# Usage

## Selecting a game

On launch, a dialog box allows selecting the game to be played. The games and associated cards are defined in the cards.yml file.

## The Pool Selector

The Pool Selector represents the top 16 cards of the draw deck as a column of buttons. At the start of the game all these cards are face down, so each button displays the total number of possible cards that can be found at each position. At the start of the game, with no cards revealed yet, these totals are all identical.

Clicking a button in the Pool Selector will update the list on the left to show the cards that might exist at that position in the deck. For example, clicking button that shows the number 4 will display the four cards which are the only possible draws at that position.

If the identity of a specific card in a specific position of the Draw Deck is known — e.g. after an epidemic or a Quiet Night event (see below) — the button will display the card's name instead of the number of possible cards.

## Drawing a card

The **Draw Card** section shows the cards that can be drawn from the top of the draw deck. After drawing a card in the game, click the button under **Draw Card** corresponding to the city that has been revealed. It will be added to the deck selected under **Card destination**.

When the app is launched, the Excluded deck is selected by default to allow setting aside cards which aren't used during this session. Select **Discard** to allow cards to be moved from the Draw Deck to the Discard Deck. You can also select **Draw (Top)** to move a card back to the top draw deck pool if necessary or if you've made a mistake.

## Epidemic

When an epidemic happens, select the card that was drawn from the bottom of the deck using the dropdown menu under **Epidemic**, then click **Shuffle as epidemic**. The selected card, along with the Discard Deck, is shuffled on top the of Draw Deck, creating a new card pool. The Pool Selector updates to show the new possible card draws.

## Drawing cards into the Draw Deck

Cards can be drawn back into the Draw Deck in one of three modes, available as separate destinations:

#### Draw (Top)

Shuffles the card into the topmost pool of cards. Use this if you've drawn a card by mistake and wish to place it back into the Draw Deck for use later.

#### Draw (Bottom)

Shuffles the card into the bottom pool of cards. Use this is you need to trigger an epidemic using a card in the Excluded deck.

#### Draw (Single)

Adds the card as a singleton to the top of the Draw Deck. Use this for the **Quiet Night** event.

## Quiet Night

The **Quiet Night** event allows you to reorder the top 8 cards of the Draw Deck. After you've drawn the cards in the game, simply click the corresponding cards in the Draw Card section to add them to your discard pile. Then, select **Draw (Single)** under **Card destination** and select the cards from the Discard Deck in the order you place them back on top of the Draw Deck.

## Stats

The **Stats** section shows the total number of cards in the deck (including excluded ones) and the number of cards in the discard pile.

It also lists the cards which are the most frequent in the Draw Deck, as well as the probability for drawing one of them during the next draw operation.
