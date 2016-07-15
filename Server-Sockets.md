#Currently Implemented Server Sockets#


### /sections/{section_id}/attendance #
  * subscription - allows a socket to listen for new users on a given section_id
  * publish - Sends the user_id and a present boolean value anytime a user_id signs in/out of that section_id
  * notes - should probably be changed to sequence_id due to logistics of multiple sections at the same time

### /sequence/{sequence_id}/code #
  * subscription - allows a socket to listen for new codes on a given sequence_id
  * publish - Sends the code of the sequence_id anytime a new code is generated for that sequence_id