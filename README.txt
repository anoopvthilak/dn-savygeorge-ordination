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

FIX THE WHATSAPP PREVIEW (one small edit)
Open index.html in Notepad (or any text editor) and press Ctrl+F.
Search for:  YOUR-DOMAIN.vercel.app
It appears 3 times. Replace each with your real address, for example
  invite-savy.vercel.app
(only the address, without https://). Save, and upload again.
Tip: WhatsApp remembers old previews. Add ?v=2 at the end of the link
when you test.

TURN ON THE RSVP FORM (after the Google Sheet is ready)
Search index.html for:  var RSVP_URL=''
Paste the Google "Web app URL" between the two quotes, like
  var RSVP_URL='https://script.google.com/macros/s/XXXX/exec'
Save and upload again. Until this is done the RSVP section stays hidden.
(To preview it before that, add ?rsvp at the end of the link.)
