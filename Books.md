![Hogwarts Library](https://s3-us-west-2.amazonaws.com/pottercraft/Hogwarts+Library+Crop.png)
## Overview

As of version 2.2.5, Ollivanders2 has a new book system. Earlier versions of the plugin use the original books which are documented [on the Ollivanders page on bukkit.org](https://dev.bukkit.org/projects/ollivanders/pages/spell-books).

Through the `/ollivanders2 books` command, a server op has access to many pre-written spell books included in this plugin. These spell books explain the effects and usage of the various spells. Every spell in the plugin is mentioned in these books, and a small amount of experience with the spells is gained by reading the book.

## Config

The only configuration related to books is [[bookLearning|Configuration#book-learning]]. 

## Command

The main books command is "books".

List all available books commands:

    /ollivanders2 books

Give yourself a specific book:

    /ollivanders2 books Standard Book of Spells Grade 1

## Sub-Commands

* list - gives you a book with all Ollivanders2 book titles
* allbooks - gives all Ollivanders2 books. This may not fit in your inventory.
* give - give a specific book to a player 

### List

List can be used to get the Hogwarts Readling List - a book containing a complete list of all Ollivanders2 books.

    /ollivanders2 books list

### Allbooks

Allbooks is used to give the admin 1 copy of all Ollivanders2 books. As the book list grows, this may not fit in your inventory. As of Ollivanders2 2.2.6, there are 38 books.

    /ollivanders2 books allbooks

### Give

Give is used to give a book to a specific player.

    /ollivanders2 books give Azami7 Standard Book of Spells Grade 1

## Notes

Every spell is contained in at least one book, so bookLearning is possible for any spell provided the server gives the player a way of obtaining the book. 