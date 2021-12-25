# Hunter Parties Module
The purpose of this module is to introduce the basic functionality of a party, such as
creating, joining, leaving and removing a party.

This module does not provide any integrations with other plugins. That
should be handled by the plugins themselves.

## Commands

| Aliases                  | Permission                     | Description                                                                                  |
|--------------------------|--------------------------------|----------------------------------------------------------------------------------------------|
| `/party`                 | `hunterparties.party`         | Gets the current status of your party                                                        |
| `/party invite <player>` | `hunterparties.party.invite`  | Invites the player to join your party                                                        |
| `/party leave`           | `hunterparties.party.leave`   | Leaves the party you are currently in                                                        |
| `/party leader <player>` | `hunterparties.party.leader`  | Assigns the leader role to a new player in                                                   |
| `/party kick <player>`   | `hunterparties.party.kick`    | Kicks the player from your party ( have to be the party leader to do this )                  |
| `/party disband`         | `hunterparties.party.disband` | Disbands your party and kicks all players from it ( have to be the party leader to do this ) |
| `/party pvp <toggle>`    | `hunterparties.party.pvp`     | Toggles pvp within your party ( have to be the party leader to do this )                     |