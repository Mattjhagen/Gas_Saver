Build a polished responsive web demo for a startup called FuelShield.

Goal:
Create a landing page for a gas price protection subscription service.

Core concept:
Customers subscribe to a monthly plan. Each plan includes a gallon allowance. Customers receive a Fuel Card. Every covered fuel purchase must be made with that card. Missing required usage or repeatedly fueling with another payment method may suspend protection. Reimbursements are capped at the included gallons. Extra gallons are billed at market price or receive no protection.

Tech:
Use plain HTML, CSS, and JavaScript in a single index.html file.

Page sections:
1. Navigation
   - Logo: FuelShield
   - Links: How it works, Plans, Protocol, FAQ
   - CTA button: View Plans

2. Hero
   - Headline: “Know your fuel cost before prices spike.”
   - Subtext explaining predictable gas protection
   - Primary CTA: Choose Your Plan
   - Secondary CTA: See How It Works
   - Visual mock Fuel Card showing:
     - FuelShield
     - Virtual card number
     - 75 GAL / MO
     - Protected Fuel Card

3. How It Works
   Three cards:
   - Subscribe monthly
   - Use your Fuel Card
   - Get protected

4. Pricing Plans
   Three plan cards:
   Bronze:
   - $29/mo
   - 40 protected gallons/month
   - Protection above $4.25/gal
   - Dedicated Fuel Card

   Silver:
   - $50/mo
   - 75 protected gallons/month
   - Protection above $3.50/gal
   - 90% monthly card-use requirement
   - Mark as “Most Popular”

   Gold:
   - $89/mo
   - 125 protected gallons/month
   - Protection above $3.25/gal
   - Priority account review

5. Fair-Use Protocol
   Explain the misuse-prevention system:
   - Fuel Card required
   - Monthly usage threshold
   - Suspension for misuse
   - Reimbursements are capped
   - Extra gallons are market price

6. Savings Calculator
   Add an interactive calculator with:
   - Pump price input
   - Protected price input
   - Covered gallons input
   - Output estimated monthly protection
   Formula:
   max(pumpPrice - protectedPrice, 0) * gallons

7. FAQ
   Include:
   - What happens if gas is below my protected price?
   - What if I exceed my gallon allowance?
   - Why require the Fuel Card every time?
   - Can protection be suspended?

8. Footer CTA
   - “Make fuel costs predictable.”
   - CTA: Request Early Access

Design requirements:
- Dark modern SaaS style
- Green and blue accent colors
- Responsive mobile layout
- Rounded cards
- Strong hero section
- Clean typography
- No external libraries
- No build tools
- Single self-contained index.html
- Use semantic HTML
- Include accessible labels for form inputs
- Smooth hover states
- Calculator should update live as inputs change

Important:
Do not use placeholder lorem ipsum.
Write complete production-quality HTML, CSS, and JavaScript.
