# Epidemic Help

## Disclaimer

**Epidemic** is an application developed for personal use, as a predictive tool when playing the Pandemic and Pandemic Legacy family of board games, and as a way of learning Python GUI development with the [Qt framework](https://www.qt.io/qt-for-python).

The author is not responsible for any malfunction or other calamity which could result from the use of this application.

**Epidemic** is in no way affiliated with the authors or publishers of **Pandemic**. All trademarks are the property of their respective owners.

This help file is not a substitute for [the official Pandemic rules](https://www.zmangames.com/en/products/pandemic/), it only explains how to use the application.

# Installation

## macOS

The application was packaged as a macOS executable using [pyinstaller](https://pyinstaller.readthedocs.io/en/stable/). The zip file containing the application can be downloaded from the `builds` folder. The application doesn't use an installer and can be run from any folder. It doesn't create preferences or any other external file. It requires macOS 10.13 High Sierra but has only been tested on macOS 10.15 Catalina. A trip to the Security & Privacy panel in System Preferences might be needed in order to explicitly allow the application to run.

## Windows

For Windows, the application is less elegantly packaged but runs just fine (tested on Windows 10). Download it from the `builds` folder. Unzip the file into any folder on your hard drive, then double-click on `epidemic.exe`.

## Run using Python

You can download the source directly and run the `epidemic.py` Python script. The script requires Python 3.7.6, as later versions of Python are not compatible with current version of Qt (5.15.1). The only modules that are required by the script are `PySide2` and `pyaml`. For macOS, `pyobjc` is needed as well. 

# Usage

## Selecting a game

On launch, a dialog box allows selecting the game to be played. The games and associated cards are defined in a `cards.yml` file (see below).

## The Infection Deck

The Infection Deck represents the top 16 cards of the in-game Infection Deck as a column of buttons. At the start of the game all these cards are face down, so each button displays the total number of possible cards that can be found at each position. At the start of the game, with no cards revealed yet, these totals are all identical.

Clicking a button in the Infection Deck will update the list on the left to show the cards that might exist at that position in the deck. For example, clicking button that shows the number 4 will display the four cards which are the only possible draws at that position.

If the identity of a specific card in a specific position of the Draw Deck is known — e.g. after an epidemic or a Forecast event (see below) — the button will display the card's name instead of the number of possible cards.

## Drawing a card

The **Draw Card** section shows the cards that can be drawn from the top of the Infection Deck. After drawing a card in the game, click the button under **Draw Card** corresponding to the city that has been revealed. It will be added to the deck selected under **Card destination** (most of the time this will be the discard pile).

Some games will ask you to set aside a card. Such a card should not be deleted from the `cards.yml` configuration file. This is what the **Excluded** deck is for. When the app is launched, the **Excluded deck** is selected by default to allow setting aside cards.

When you are finished and are ready to start the game, select **Discard** as the destination to allow cards to be moved from the Infection Deck to the Discard Pile.

## Epidemic

When you draw an epidemic from the player deck, reveal a card from the bottom of the Infection Deck as per the game rules. Then use the dropdown menu under **Epidemic** to select that card and click **Shuffle as epidemic**. The selected card, along with the Discard Deck, is shuffled on top the of the Infection Deck, creating a new card pool. The Infection Deck updates to show the new possible card draws.

## Putting cards back into the Infection Deck

Cards can be put back into the Infection Deck in one of three modes, available as separate destinations:

#### Infection (Top)

Shuffles the card into the topmost pool of cards. Use this if you've drawn a card by mistake and wish to place it back into the Draw Deck for use later.

#### Infection (Bottom)

Shuffles the card into the bottom pool of cards. Use this is you need to trigger an epidemic using a card in the Excluded deck.

#### Infection (Single)

Adds the card as a singleton to the top of the Draw Deck. Use this for the **Forecast** event.

## Forecast

The **Forecast** event allows you to reorder the top 8 cards of the Infection Deck. After you've drawn those 8 cards in the game, click the corresponding cards in the Draw Card section to add them to your discard pile. Then, select **Infection (Single)** under **Card destination** and select the cards from the Discard Deck in the order you with to place them back on top of the Infection Deck (bottom-most card first).

## Stats

The **Stats** section shows the total number of cards in the deck (including excluded ones) and the number of cards in the discard pile.

It also lists the cards which are the most frequent in the Infection Deck, as well as the probability for drawing one of them during the next draw. For example, if the top 4 cards are Atlanta, Cairo and two copies of Los Angeles (in an unknown order), the stats will show Los Angeles with a top probability of 50%.

## Adding cards to Legacy games

When playing **Pandemic Legacy** games, more cards are discovered and, sometimes, destroyed. Since a game's progress is unpredictable, these changes to the Infection Deck need to be updated manually by editing the `cards.yml` file. It can be edited using any plain-text editor and its contents should be self-explanatory. You can safely delete games or language versions that you do not need.

#### On macOS

Right-click the application and choose Show Package Contents. Navigate to the `Contents/Resources/data` folder and open the `cards.yml` file. Save the file and restart the application for changes to take effect.

#### On Windows

Inside the application's folder, find the `data` folder and edit the `cards.yml` file. Restart the application for any changes to take effect.