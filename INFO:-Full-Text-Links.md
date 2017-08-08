
Records returned as a result of issuing a SEARCH (as opposed to a RETRIEVE) will not include the direct link to the PDF document, even if the user is not a guest. Rather, you need to issue a RETRIEVE request for that record.

In addition, the PDF link will eventually expire, so it is highly recommended you send a RETRIEVE call at the moment the user indicates they want a PDF, and forward the user to the PDF URL.  In other words, don’t put the PDF URL directly on the page the user is viewing the record on – show a PDF Icon or Link, but when a user clicks on it, in the background, issue the RETRIEVE request to grab the URL, then forward your user there immediately.  This will prevent the links from timing out when the user is looking at the screen, and will prevent users from copying links that will expire and trying to send them to others.
 
If Record.FullText.Text.Availability == 1, send a RETRIEVE call, and you will find the complete HTML full text of the article in the RETRIEVE response.
   

