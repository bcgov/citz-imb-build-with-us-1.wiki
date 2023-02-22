## Goal
<!-- WHAT DOES FINISHED LOOK LIKE ? -->
### ![](https://img.shields.io/badge/what_does_finished_look_like-coral?style=for-the-badge)

In this matching game, you will be given a board of cards featuring people or points. Flip over two cards at a time and try to match two of the same person to add them to your 'My Discovery' page. If you match two point cards, you will receive the points at the end of the completed board. The game will continue to load new boards until all people in your Discovery have been found.  


## Actions

### High-Level Overview
<!-- WHAT ARE THE STEPS NEEDED TO COMPLETE PAIR PALOOZA -->
### ![](https://img.shields.io/badge/what_are_the_steps_needed_to_complete_pair_palooza-coral?style=for-the-badge) 

- Complete Board Endpoint –– [Backend] ExpressJS
- Complete Game Endpoint –– [Backend] ExpressJS
- Complete the Matching Game Logic –– [Frontend] JavaScript

### Cases
<!-- WHAT HAPPENS ON A SUCCESSFUL MATCH? -->
### ![](https://img.shields.io/badge/>>>_what_happens_on_a_successful_match-magenta?style=for-the-badge) 

> The game pauses and won't let you click any more cards for a brief period of time. There will be some effect to indicate a successful match (visual effect, sound). Points and discoveries will be added to the side bar.  


<!-- WHAT HAPPENS ON AN UNSUCCESSFUL MATCH? -->
### ![](https://img.shields.io/badge/>>>_what_happens_on_an_unsuccessful_match-magenta?style=for-the-badge) 

> The game pauses and won't let you click any more cards for a second. Afterward, the cards will flip back over.  

<!-- WHAT HAPPENS ON BOARD COMPLETION? -->
## ![](https://img.shields.io/badge/>>>_what_happens_on_board_completion-magenta?style=for-the-badge)   

> The rewards for completing the board will be displayed on the right side of the screen as you complete the board. Points and discovery are only awarded after the completion of a board, when a request to the API is made at the `POST /pair-palooza/board/completion` endpoint. This endpoint will need to send the number of points to be awarded to the user, and identify who the user has discovered from the pool of people for the 'My Discovery' page.  

<!-- WHAT HAPPENS ON GAME COMPLETION? -->
### ![](https://img.shields.io/badge/>>>_what_happens_on_game_completion-magenta?style=for-the-badge) 

> The final board will trigger the board completion endpoint, so that will not need to be handled here. A user's journey will be updated in the database.  


***

## Pre-work
<!-- WHAT HAS BEEN DONE ALREADY? -->
### ![](https://img.shields.io/badge/what_has_been_done_already-coral?style=for-the-badge)

- Card Components (HTML CSS)  
- Board Component - CARD GRID (HTML CSS)  
- Page Layout (HTML CSS)  
- Database Table (POSTGRES)  
- Some of the Matching Game Logic (Frontend JavaScript)  


