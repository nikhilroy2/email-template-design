We are looking for a top-level email designer to create a premium transactional purchase confirmation email, a platform used at large-scale live events (concerts, festivals, clubs).
This is NOT a marketing email.

--- LOGO ZIP ATTACHED

This is a mission-critical operational email used by customers during live events.
Users may show this email at the bar or staff in case of issues.
It must be clear, reliable, and instantly understandable.

Context
Orlay Pay is used in high-density environments (up to 80,000 people), often with:
poor connectivity
slow loading
mobile-only usage
This email must work perfectly in real-world conditions, not just look good.
Technical constraints (STRICT)
Total email weight: under 50 KB
Inline CSS only
Table-based layout (email-safe)
Max width: 600px
Mobile-first design
No external fonts
No heavy images
No background images
No JavaScript

Images:
Logo: PNG under 5 KB
QR code: base64 inline PNG (~200x200px, max 8 KB)
Design goals
Premium and modern
Extremely clear hierarchy
Instantly scannable
Trustworthy and operational
Works even under stress (crowds, low signal)
Visual priority (MANDATORY)
The design must clearly prioritize:
CTA “Apri il tuo ordine”
Total amount paid
Order code
Proof-of-payment message
If this hierarchy is not respected, the design will not be accepted.

Sections (in order)

1. Header
Logo (small)
“Pagamento riuscito”
Order code visible

2. Proof-of-payment (CRITICAL)
Highlighted box (amber)
Text:
“Importante: questa email è la tua prova di pagamento. Conservala fino al ritiro.”
This must be visually strong.

3. Main CTA
Primary button:
“Apri il tuo ordine”
Below:
QR code (same link)
Label:
“Oppure scansiona dal telefono”
QR is a support element, NOT the primary access

4. Apple Wallet (optional)
Only if enabled
Can be skipped in first version

5. Event info
Event name
Date
Location
Compact and clean

6. Pickup points
Grouped by location
Example:
Bar principale
2× Cocktail con occhio
Cocktail corner
1× Cocktail semplice
7. Order summary (VERY IMPORTANT)

Clean table with:
Subtotale
Commissione servizio
Mancia (if present)
Gift card usata (if present, negative)
Totale pagato (highlighted)
Payment method below

Receipts
Text:
“Documenti fiscali”
Links:
Ricevuta 1, Ricevuta 2
Must be clear and accessible

9. Support + Footer
Support email
Support link
“Orlay Pay by TicketSms”
Website

Required states (IMPORTANT)
Your design must support:
With / without tip
With / without gift card
One / multiple receipts
One / multiple pickup points
Fallback requirements
The email must work even when:
Images are blocked
QR code is not visible
Dark mode is active
Brand guidelines
Primary: #0c1c36
Accent: #f8fafc
Success: #16a34a
Warning: #f59e0b
Tone:
Premium, minimal, clean
Example data

Use this real example:
Order code: EC9Jtgz4
Event: Cantier Disco House
Date: 31 October 2027
Location: Olbia
Items:
2× Cocktail con occhio — €15.00
1× Cocktail semplice — €10.00
Pickup:
Bar principale → 2× Cocktail con occhio
Cocktail corner → 1× Cocktail semplice
Subtotal: €40.00
Fee: €1.36
Tip: €2.00
Gift card: -€10.00
Total: €33.36
Deep-link:
https://orlaypay.com/orders/EC9Jtgz4?key=example
Receipts:
https://orlaypay.com/receipt/EC9Jtgz4/1
Deliverables
Figma file
Desktop version (600px)
Mobile version (375px)
Light and dark preview
Italian primary copy (English optional)
What we evaluate
Visual hierarchy
Clarity of total and payment proof
Usability in real conditions
Mobile readability
Premium feel
Realistic implementation feasibility
Final note
This is not a “nice looking email” project.
This is a real product component used in live events.
We are looking for a designer who understands UX under pressure, not just visuals.
