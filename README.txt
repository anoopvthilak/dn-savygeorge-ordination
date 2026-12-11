PRIESTLY ORDINATION INVITATION - Dn Savy George SJ
How to put this on Vercel (no coding needed)

WHAT IS IN THIS FOLDER
  index.html          - the whole invitation (photos, music and design are inside it)
  og.jpg              - the picture shown when the link is shared on WhatsApp
  savy-hero-new.jpg   - Savy's photo at the top of the page
  ihs-done.png, ihs-pend.png - the Jesuit logo used on the journey timeline
KEEP ALL FIVE FILES TOGETHER in the same folder.

STEPS
1. Go to vercel.com and sign in.
2. Click "Add New" > "Project" and upload this folder
   (unzip the file first, then drag the folder in).
3. Leave all settings as they are and click "Deploy".
4. Vercel gives you a link like  your-name.vercel.app  - open it on your
   phone and check everything.

WHATSAPP / SOCIAL PREVIEW
index.html uses og.jpg (1200 x 630) as the social-sharing thumbnail.
The image path is deployment-safe, so it works on any Vercel or custom domain.
After deploying, test the public URL. Social apps may cache old previews;
add ?v=2 to the link when testing a refreshed card.

TURN ON THE RSVP FORM (after the Google Sheet is ready)
Search index.html for:  var RSVP_URL=''
Paste the Google "Web app URL" between the two quotes, like
  var RSVP_URL='https://script.google.com/macros/s/XXXX/exec'
Save and upload again. Until this is done the RSVP section stays hidden.
(To preview it before that, add ?rsvp at the end of the link.)
