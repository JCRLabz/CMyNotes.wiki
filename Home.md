# CMyNotes
<img src="https://github.com/JCRLabz/CMyNotes/blob/master/CMyNotes/Images.xcassets/AppIcon.appiconset/iTunesArtwork%402x.png" width="10%"/>

### Idea
This came from the pain of opening manually a few apps to review and comment attachments that arrive through email App.
The idea is open the attachment, review, annotate and send it to the sender all from the same app.

### Process pipeline
* Use the open in/share option from the email to open the attachment from CMyNotes 
* Use edit option to annotate/comment on the document
* Overlay the comments/annotations on the original page(s)
* Use share option of the CMyNotes to share the edited pages along with annotation. 
* Only annotated pages are shared as PDF pages to the recipient

### Architecture
There are two layers - Original Text layer and annotation layer. *** Incomplete