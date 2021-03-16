When we delete a line we send a score to the server:

INCR_NB_LINE_BLOCK : payload {nbLineDelete : 5};

Server:
* broadcast nb line delete to all client
INCR_NB_LINE_BLOCK payload : {nbLineDelete}
Client
INCR_NB_LINE_BLOCK -->