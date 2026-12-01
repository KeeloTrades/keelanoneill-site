# keelanoneill.com

One-page site for Keelan O'Neill (sole trader, ABN 31 318 581 151, trading as AI Chads).
Made 2026-12-01 so Meta business verification has a website that matches the legal name.

- Hosting: GitHub Pages from this repo's `main` branch, free. `CNAME` holds the domain.
- Domain and DNS: Squarespace (keelanoneill.com). Custom records added 2026-12-01:
  four `A @` records to 185.199.108.153, .109, .110, .111 and `CNAME www` to keelotrades.github.io.
  The "Squarespace Defaults" preset (Coming Soon page) was deleted. Google email records untouched.
- To change the page: edit `index.html`, commit, push. Live in about a minute.
- Undo: delete the custom records in Squarespace DNS and re-add the Squarespace Defaults preset
  (DNS Settings, Add Preset), then delete this repo or turn off Pages.
