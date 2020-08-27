# Pandemic Card Tracker Help

## Disclaimer

**Pandemic Card Tracker** is an application developed for personal use, as a predictive tool when playing the Pandemic and Pandemic Legacy family of board games, and as a way of learning Python GUI development with the [Tkinter library](https://docs.python.org/3/library/tkinter.html). The author is not responsible for any malfunction or other calamity which could result from the use of this application.

**Pandemic Card Tracker** is in no way affiliated with the authors or publishers of **Pandemic**. All trademarks are the property of their respective owners.

This help file is not a substitute for [the official Pandemic rules](https://www.zmangames.com/en/products/pandemic/). It only explains how to use the application to those who already know them.

# Installation

## macOS

The zip file containing the application can be downloaded from the dist folder. The application doesn't require any installation and can be run from any folder. It doesn't create preferences or any other external file.

## Windows or Linux

The application was packaged as a macOS executable using [py2app](https://py2app.readthedocs.io/en/latest/). Although it hasn't been tested, the source code (available from the Code tab above) should run on a Windows or Linux machine from a Python 3 command line. The only files needed are the three .py files and the img folder:

* Select Download ZIP and save the GitHub repository to your hard drive.
* Delete the dist folder which contains the macOS application.
* Execute the following command in a terminal window:
`python3 pandemic.py`

# Usage

## The Draw Deck

The Draw Deck section shows the top 16 cards of the draw deck as a list of buttons. At the start of the game all these cards are hidden, so each button displays the total number of possible cards that can be drawn each time. A list of these possible cards is displayed left of the Draw Deck.

Clicking a button in the Draw Deck will update the list to show the cards that might be drawn from that position in the deck. For example, clicking button that shows the number 4 will display the four cards which are the only possible draws at that position.

If the identity of a card in a certain position of the Draw Deck is known — e.g. after an epidemic or a Quiet Night event (see below) — the button will display the card's name instead of the number of possible cards.

## Drawing a card

After drawing a card in the game, click the button under **Draw Card** corresponding to the city that has been revealed. It will be added to the deck selected under **Card destination**.

When the app is launched, the Exile deck is selected by default to allow setting aside cards which aren't used during this session. Select **Discard** to allow cards to be moved from the Draw Deck to the Discard Deck. You can also select **Draw** to move them back if necessary or if you've made a mistake.

The buttons for drawing cards reflect the current state of the Draw Deck. If the card at the top of the Draw Deck is known, it will be the only possible draw choice.

## Epidemic

When an epidemic happens, select the card which was drawn from the bottom of the deck using the dropdown menu under **Epidemic**, then click **Shuffle as epidemic**. The selected card, along with the Discard Deck, is shuffled on top the of Draw Deck. The Draw Deck updates to show the new possible card draws.

## Quiet Night

The **Quiet Night** event allows you to reorder the top 8 cards of the Draw Deck. After you've drawn the cards in the game, simply click the corresponding cards in the Draw Card section to add them to your discard pile. Then, select **Draw** under **Card destination** and select the cards from the Discard Deck in the order you place them back on top of the Draw Deck.

## Stats

The **Stats** section shows the total number of cards in the deck (including exiled ones) and the number of cards in the discard pile.

It also lists the cards which are the most frequent in the Draw Deck, as well as the probability for drawing one of them during the next draw operation.

