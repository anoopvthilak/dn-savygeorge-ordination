PRIESTLY ORDINATION INVITATION - Dn Savy George SJ
How to put this on Vercel (no coding needed)

WHAT IS IN THIS FOLDER
  index.html          - the whole invitation (photos, music and design are inside it)
  og.jpg              - the picture shown when the link is shared on WhatsApp
  savy-hero-new.jpg   - Savy's photo at the top of the page
  ihs-done.png, ihs-pend.png - the Jesuit logo used on the journey timeline
  bgm.mp3             - the background music (Take, Lord, Receive)
  bishop-new.jpg      - the Bishop's photo
KEEP ALL SEVEN FILES TOGETHER in the same folder.

STEPS
1. Go to vercel.com and sign in.
2. Click "Add New" > "Project" and upload this folder
   (unzip the file first, then drag the folder in).
3. Leave all settings as they are and click "Deploy".
4. Vercel gives you a link like  your-name.vercel.app  - open it on your
   phone and check everything.

WHATSAPP AND OTHER LINK PREVIEWS
The preview tags in index.html use this public address:
  https://dn-savygeorge-ordination.vercel.app/
If the public domain changes, update every occurrence of that address
in the page head, including the canonical, Open Graph and Twitter tags.
Keep og.jpg next to index.html, publicly accessible without a login.
After deploying, open the /og.jpg URL and confirm it displays the image.
The image tags also include a version query to request a fresh image
URL. If og.jpg changes, update that version in all three image tags.
After deploying, test with a new page query, such as ?v=8, in WhatsApp
on the phone. Existing messages may retain their previous previews.
WhatsApp controls the card layout; valid metadata makes a large preview
eligible but cannot force the image to appear above the text.

TURN ON THE RSVP FORM (after the Google Sheet is ready)
Search index.html for:  var RSVP_URL=''
Paste the Google "Web app URL" between the two quotes, like
  var RSVP_URL='https://script.google.com/macros/s/XXXX/exec'
Save and upload again. Until this is done the RSVP section stays hidden.
(To preview it before that, add ?rsvp at the end of the link.)
