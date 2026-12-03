TARGET CHICKEN - STATIC ONLINE SHOPPING WEBSITE

Files:
- index.html       Home page
- shop.html        Product listing, search and category filter
- product.html     Product details (uses ?id=1, ?id=2, etc.)
- cart.html        Shopping cart and WhatsApp order handoff
- about.html       About the brand
- contact.html     Contact page with demo-only form
- styles.css       Responsive styling and brand colours
- script.js        Product catalogue and browser cart logic
- assets/          Logo image

HOW TO USE
1. Extract the ZIP file.
2. Keep all HTML files, styles.css, script.js and assets folder together.
3. Open index.html in a browser.
4. Edit product names, prices and image URLs in script.js.
5. Replace placeholder phone/address in contact.html.
6. In script.js, change the WhatsApp link in checkoutWhatsApp() to your full business number:
   window.open("https://wa.me/91XXXXXXXXXX?text="+msg,"_blank")

IMPORTANT
- This is a static front-end website. No database or server is included.
- Cart data is stored in the visitor's browser localStorage.
- Contact form is demo-only and does not submit anywhere.
- Prices and products are sample content. Confirm actual prices, stock and delivery terms before publishing.
- Product photos are remote image URLs and require internet access.
- For production use, configure a real WhatsApp number and verify image licensing.
