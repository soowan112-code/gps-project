MONEY RAIN ATM — GPS AR prototype

Files
- index.html: interactive AR / desktop preview
- atm.glb: supplied ATM model
- dollar_bill.png: stylized USD play-money texture (NOT LEGAL TENDER)
- lucky_cash_poster.png: promotional poster
- atm_promo.mp4: looping promotional / glitch animation

How to run
1. Keep all five files together and deploy the folder to GitHub Pages or Vercel.
2. Open the deployed HTTPS URL. Choose 3D preview (works on desktop), or GPS AR (mobile outdoors).
3. Choose $10 / $100 / $1000 and press WITHDRAW.
4. Bills eject from the ATM's front cash slot, then additional bills rain from above.
5. RESET / replay to repeat.

Notes
- The cash slot is an approximate overlay location for this GLB: root x=0, y=.88, z=.435.
  Fine adjustment may be necessary depending on model angle and the front geometry.
- GPS origin (from supplied HTML): 36.8502819, 127.1515937.
- GPS positioning is NOT precise ground tracking; exact real-world surface occlusion is not implemented.
- MP4 is muted by default; ATM effects are available via the sound button.
- Camera/GPS require HTTPS and browser permissions.
- The 3D loading/rendering behavior needs final validation on the intended mobile phone.
