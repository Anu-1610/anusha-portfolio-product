Anusha Devarakonde portfolio. Plain static HTML, no build step.

DEPLOY (important): upload EVERYTHING in this package, not index.html alone.
Easiest: in Netlify, open your site > Deploys, and drag the ZIP file itself onto the upload area.
If you unzip first, drag the whole unzipped folder.

The homepage looks complete on its own because its styling is built in, but every
case study link, deck link and the resume download needs the other files:
  index.html, case-radar.html, case-vitafit.html, case-crafto.html, case-mealease.html, assets/ (9 PDFs)

Check after deploying: open  <your-site>/case-radar.html  and  <your-site>/assets/Anusha_Devarakonde_Resume.pdf
Both must load. If either shows "Page not found", the upload was incomplete.

Contact form: in Netlify, enable Forms detection, redeploy once, then send a test message.
