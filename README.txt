DRIVEX — Static car rental demo
Open index.html directly or upload the entire folder to static hosting.
No build, backend, or external JS libraries. Google Fonts requires internet; fallback fonts work offline.
CONFIGURATION: Set WHATSAPP_NUMBER (91 + ten digits) and EMAIL at the top of js/main.js. Chauffeur rates are in CHAUFFEUR. Calls and WhatsApp are intentionally disabled until configured. WhatsApp opens a draft, not a confirmed booking.
FLEET: Edit CARS in js/cars.js. Keep IDs unique and match images/cars/ID.png. Rates are INR per unit. Specs, years, prices and availability are illustrative. Verify all with the client. For a new brand, update marks in main.js.
IMAGES: 20 generated illustrative car images, cropped from a composite and upscaled to 1280x720 PNG. Replace with licensed actual fleet photos for launch. Brand marks are text approximations, not official logos; replace with approved brand artwork. No SVG used.
CONTENT: Replace sample testimonials, rating, years in business, support claims, opening hours, service terms and contact details in index.html. Confirm rental taxes, deposits, insurance, driver eligibility, mileage limits and cancellation terms before launch. No availability checks, payment, or server storage are implemented.

MULTI-PAGE EDITION: index.html, about.html, brands.html, cars.html, services.html, contact.html. Shared header/footer/booking markup is in js/layout.js. Brand links pass URL query parameters to cars.html. No fetch or server required. Images are retained AI illustrations, not verified photographs. Replace with original vehicle photos before launch.

Homepage update: images/home/hero.png is a new AI-generated cinematic image. Featured cars use existing illustrative fleet PNGs. Replace all illustrative assets with approved actual fleet photos before launch.
